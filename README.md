# mydl

mydl downloads video or audio from a link. You run it on your own computer or server. After a short setup you can paste the link into a small web page or send it from your own script. You can also run one command in a terminal.

It's built on [yt-dlp](https://github.com/yt-dlp/yt-dlp), an open source downloader, with [FFmpeg](https://ffmpeg.org) to join and convert media. Setup steps are under [install and run](#install-and-run).

## Web page

Open the page, paste a link, choose video or audio and press **download**, and the link to your file appears on the next page.

- For YouTube, the server downloads the media first. Video that comes as separate picture and sound is merged into MP4, and audio is converted to M4A. The server reuses that file for one hour by default.
- For other sites, the link points straight at media on that site, and the server saves no copy. You can get a video file back when you ask for audio, and the link may be the first format yt-dlp lists.

## Terminal

With the Python environment from [install and run](#install-and-run) active, pass the link, then `audio` if you only want the sound. You'll find the file in the folder you ran the command from.

```bash
python app-cli.py "<url>"          # video
python app-cli.py "<url>" audio    # MP3, which needs FFmpeg
python app-cli.py help
```

The script treats a link as YouTube when the address contains `youtube`. A `youtu.be` short link lacks that word and is handled like any other site. For YouTube links it picks the best video format that already includes sound.

## Developer guide

### Install and run

You need [uv](https://docs.astral.sh/uv/) and, for merging and audio conversion, FFmpeg. The tests and the linter run on Python 3.14.

```bash
git clone https://github.com/danolez1/mydl.git
cd mydl
uv venv --python 3.14
uv pip install --require-hashes -r requirements.txt
source .venv/bin/activate
```

yt-dlp's [documentation](https://github.com/yt-dlp/yt-dlp#dependencies) says full YouTube support needs the `yt-dlp-ejs` package and a JavaScript runtime such as Deno. Neither `requirements.txt` nor the Dockerfile includes them.

Read this before you open the server to other people:

- The routes have no sign-in, including the admin one. Put your own access control in front of them.
- The web app also sends requests through public proxies from open lists.
- yt-dlp uses a `cookies.txt` file in the working directory on those proxied requests too.

Start the web app from the repository root, then open `http://localhost:3000`:

```bash
fastapi run app-web.py --host 127.0.0.1 --port 3000
```

The Docker image includes FFmpeg:

```bash
docker build -t mydl .
docker run -p 127.0.0.1:3000:3000 mydl
```

At each start the container also tries to install the newest yt-dlp pre-release in the background, outside the locked versions.

### API

| Route | Purpose |
|---|---|
| `GET /` | The web page |
| `GET /dl?url=...&type=video` | Returns an HTML page with the download link |
| `POST /download` | Returns the download link as JSON |
| `GET /files/{filename}` | Serves a cached file as a download |
| `GET /healthz` | Proxy and cache counts and time limits |
| `POST /admin/refresh-proxies` | Fetches and checks the proxy lists again |

```bash
curl -X POST http://localhost:3000/download \
  -H "Content-Type: application/json" \
  -d '{"url": "<url>", "type": "audio"}'
```

`type` is `video` (the default) or `audio`. Every answer has `download_url`, `cached` and `source`. The value of `source` is `youtube`, `cache` or `direct`.

- `youtube` and `cache` answers add `expires_in_sec` and `content_type`.
- `youtube` and `direct` answers add `proxy_used`. Its value is `null` when no proxy was used.
- For a playlist address, the returned file or link is the first entry. yt-dlp may process the other entries too.

| Status | Meaning |
|---|---|
| 400 | yt-dlp failed with an error that the app does not retry |
| 502 | Every attempt failed. Refusals such as a private or unavailable video are retried and end here |
| 500 | Any other error |
| 504 | The request passed its time limit |

### Proxies

When the web app starts, and every 12 hours after that, it reads three public proxy lists. It keeps up to 300 public addresses that can open a playable YouTube page.

Each request tries a direct connection first and then random proxies, up to 20 attempts in total by default. The app skips a proxy for two hours after three failures.

- The app writes the checked list to `PROXY_FILE`. With the default value, a local run rewrites the tracked `proxies.txt`.
- To add your own, put one `IPv4:port` per line in that file. Every entry is used as an HTTP proxy.
- Your entries are tested at start along with the public ones. When any proxy passes, the file is rewritten with up to 300 passing ones, and entries of yours can be dropped.

### Settings

All settings are environment variables.

| Variable | Default | Meaning |
|---|---|---|
| `PUBLIC_BASE` | empty | Base address for file links. When empty, it comes from the request |
| `CACHE_DIR` | `cache` | Folder for downloaded files |
| `CACHE_TTL_SEC` | `3600` | How long a file is reused, in seconds |
| `CACHE_MAX_BYTES` | 5 GiB, in bytes | Cache size limit, oldest files removed first |
| `REQUEST_TIMEOUT_SEC` | `300` | Time limit for one request |
| `COOKIES_FILE` | `cookies.txt` | Cookies file, read if present at start |
| `USER_AGENT` | an Android Chrome string | Browser name sent to sites |
| `PROXY_FILE` | `proxies.txt` | Proxy list file |
| `PROXY_SOURCES` | three public lists | Comma separated list addresses |
| `PROXY_REFRESH_INTERVAL_SEC` | `43200` | Time between list refreshes |
| `PROXY_VERIFY_CONCURRENCY` | `200` | Proxies checked at once |
| `PROXY_VERIFY_TIMEOUT_SEC` | `10` | Time limit for one proxy check |
| `PROXY_KEEP_MAX` | `300` | Most proxies kept |
| `PROXY_SOCKET_TIMEOUT` | `8` | yt-dlp network timeout, in seconds |
| `MAX_PROXY_ATTEMPTS` | `20` | Connection attempts per request, direct one included |
| `PROXY_BAN_FAILS` | `3` | Failures before a proxy is skipped |
| `PROXY_BAN_SEC` | `7200` | How long it is skipped |
| `PORT` | `3000` | Port the container start script listens on. The image health check and the compose file expect 3000 |

### Deployment

`infra/docker-compose.prod.yml` is the production setup on [Dokploy](https://dokploy.com), a self-hosted deployment tool. It pulls the image `127.0.0.1:5000/mydl/api` from a registry on that server. [ci-local](https://github.com/danolez1/ci-local), a local build runner, publishes the image on `git push`.

The host needs the external `dokploy-network` Docker network and the Docker log driver for Loki, a log server.

- You must set `APP_DOMAIN` to the public host name.
- `MYDL_IMAGE_TAG` picks the image tag (default `prod`), and `LOKI_URL` points at the log server.
- In the compose file, `PUBLIC_BASE`, `CACHE_TTL_SEC`, `CACHE_MAX_BYTES`, `REQUEST_TIMEOUT_SEC` and `MAX_PROXY_ATTEMPTS` are passed through to the container.

### Tests and layout

```bash
uv run --no-project --python 3.14 --with-requirements requirements-dev.txt pytest -q
uv run --no-project --python 3.14 --with-requirements requirements-dev.txt ruff check .
```

To turn on the git hooks, run `git config core.hooksPath .githooks`.

- `commit-msg` checks for a Conventional Commits subject.
- `pre-commit` runs Ruff, the linter.
- `pre-push` checks the locked packages for known vulnerabilities and scans for secrets with gitleaks. You must have gitleaks installed to push. The hook then runs ci-local when that is installed.

| Path | Contents |
|---|---|
| `app-web.py` | Web app, proxy handling and cache |
| `app-cli.py` | Terminal script |
| `utils.py` | Format picking for the terminal script |
| `templates/` | The two web pages |
| `Dockerfile`, `entrypoint.sh` | Container image and start script |
| `infra/` | Production compose file |
| `tests/`, `scripts/hooks/` | Tests and git hook scripts |
| `ci-local.yaml` | Test and image build settings |

## Licence

mydl is released under the [MIT](LICENSE) licence.
