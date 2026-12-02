# YouTube → MP3 Converter

React + Vite + Tailwind frontend, Node + Express backend, FFmpeg for encoding, yt-dlp for link fetching.
Convert audio you own or have permission to use. Two inputs: a YouTube link, or a local audio/video file upload.

## Run locally
Requires Node 20+, `ffmpeg` and (for links) `yt-dlp` on your PATH.

```bash
npm run install:all
npm run dev:server    # http://localhost:8080
npm run dev:client    # http://localhost:5173 (proxies /api)
```

## Production
```bash
docker build -t mp3-converter .
docker run -p 8080:8080 --read-only --tmpfs /tmp mp3-converter
```
Deploy the Dockerfile to Fly.io, Render or Railway (a small 512 MB instance is enough; set `MAX_CONCURRENT=1` on 256 MB).
Copy `.env.example` for all options.

## How it works
- `POST /api/jobs/url` or `/api/jobs/upload` creates a job; the client polls `GET /api/jobs/:id` for progress.
- `GET /api/jobs/:id/audio` streams the MP3 (range requests supported) for preview; `?download=1` downloads it.
- Each job gets a private `0700` temp directory named by a random UUID. The source file is deleted right after
  encoding, the MP3 and job are deleted `FILE_TTL_MINUTES` after completion, and the whole temp dir is wiped on boot/shutdown.
- Safeguards: strict YouTube host and video-ID validation (URLs are rebuilt canonically), `spawn` with argument arrays
  (no shell), `--` before URLs, upload extension allowlist plus ffprobe audio check, size and duration caps,
  concurrency limit, per-IP rate limiting, Helmet headers, rights-confirmation required on every request.

## Legal and operational notes
- YouTube's Terms of Service generally prohibit downloading content except through features YouTube provides.
  Link conversion is only appropriate for content you own, that is licensed for it (e.g. Creative Commons),
  or that you have permission to download. You are responsible for how you deploy and use this.
- The app does not bypass DRM, logins, cookies, or access controls, and has no proxy or circumvention features.
  Private, age-restricted or blocked videos simply fail.
- YouTube often blocks requests from cloud datacenter IPs, so link mode may be unreliable on hosted servers.
  Set `ENABLE_URL_DOWNLOADS=false` to run a file-upload-only service, which is the safest public deployment.
- Keep yt-dlp current (the Docker build pulls the latest release).
