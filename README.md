**[Universal Downloader](https://apify.com/dz_omar/universal-downloader?fpr=smcx63)** downloads **any file from the web** — videos, images, PDFs, documents, archives and more — into Apify storage with **permanent download links**, **custom headers and cookies**, **proxy support**, **automatic retries** and **HLS-to-MP4 conversion** for Zoom recordings. Run it as a normal Actor or call it as an HTTP API.

Perfect for **developers and automation builders**, **content archivists** and **data teams** who need files, not just links.

## What does Universal Downloader do?

- **Any file type** — automatic MIME type detection for media, documents, archives, executables and web assets.
- **Unique file names** — a 6-character URL hash (`hqdefault-a3f5c2.jpg`) prevents overwrites when many files share a name.
- **HLS stream conversion** — Zoom `.m3u8` clips are converted to MP4 with FFmpeg, headers preserved, with a normal-download fallback.
- **Custom requests** — method, headers (auth, user agent) and a custom file name per URL.
- **Streaming downloads** — large files without memory limits.
- **Smart retries** — multiple fallback strategies; one failed file never stops the batch.
- **HTTP API mode** — a warm server for instant downloads from webhooks and apps.

### What does each result contain?

For every URL: the original URL, status, file name, content type, file size, download speed and duration, and a secure link to the stored file — or, on failure, the error details and retry information. A summary with success rate and timing covers the whole batch.

### Who uses Universal Downloader?

- **Bulk image downloads** — thumbnails, avatars and screenshots without overwrites.
- **Content archiving** — documents and media preserved in your own storage.
- **Zoom recordings** — HLS clips converted to downloadable MP4.
- **Document processing** — PDFs and spreadsheets fetched for automated pipelines.
- **API integration** — a download endpoint for your apps and other Actors.

### Why use Universal Downloader on Apify?

Running it on Apify gives you **API access**, **scheduling**, **monitoring**, **integrations** (Make, Zapier, n8n, webhooks), **key-value storage with signed URLs** and **proxies** without managing infrastructure.

## How to download files with Universal Downloader

1. Open [Universal Downloader](https://apify.com/dz_omar/universal-downloader?fpr=smcx63) in Apify Console.
2. Add the files to **URLItem** — each with a URL and, optionally, method, headers and a file name.
3. Keep **Unique file names** on (default) when several files may share a name.
4. Enable a **proxy** if a source rate-limits or is region-specific.
5. Click **Start**, then download each file from its storage link, or fetch the results over the API.

## How much does it cost to download files?

You pay per file downloaded:

| Event | FREE | BRONZE | SILVER | GOLD |
|---|---|---|---|---|
| File downloaded | $0.009 | $0.006 | $0.005 | $0.004 |

- **1,000 files** cost about **$9** on the FREE plan price and **$4** on GOLD.
- Group many URLs into one run for the best efficiency.

## Input and output examples

### Input

```json
{
  "URLItem": [
    {
      "url": "https://example.com/document.pdf",
      "method": "GET",
      "headers": {},
      "fileName": "my-document.pdf"
    },
    { "url": "https://i.ytimg.com/vi/qDnkaAzi5gE/hqdefault.jpg" },
    { "url": "https://i.ytimg.com/vi/8mQPABefJ5k/hqdefault.jpg" }
  ],
  "uniqueFileNames": true,
  "proxyConfig": { "useApifyProxy": false }
}
```

| Field | Default | What it does |
|---|---|---|
| `URLItem` | — (required) | Files to download: `url`, optional `method` (GET), `headers`, `fileName` |
| `uniqueFileNames` | `true` | Append a deterministic 6-character URL hash to each name |
| `proxyConfig` | no proxy | Apify proxy: groups (RESIDENTIAL / DATACENTER), country, session |

The two thumbnails above are saved as `hqdefault-a3f5c2.jpg` and `hqdefault-7b92d1.jpg` instead of overwriting each other.

### Zoom HLS clip

```json
{
  "URLItem": [
    {
      "url": "https://file-paa.zoom.us/file/.../hls/Clip.m3u8",
      "headers": { "Origin": "https://zoom.us" }
    }
  ]
}
```

### Call it as an API

The Actor can also run as a warm HTTP server. Send the same JSON as the run input to `/api/download`:

```bash
curl -X POST "https://your-actor-id.apify.actor/api/download" \
  -H "Authorization: Bearer YOUR_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"URLItem": [{"url": "https://i.ytimg.com/vi/qDnkaAzi5gE/hqdefault.jpg"}], "uniqueFileNames": true}'
```

| Endpoint | Purpose |
|---|---|
| `POST /api/download` | Process download requests (always use this path — POST `/` returns "Cannot POST /") |
| `GET /health` | Server status and uptime |
| `GET /api/status` | Server configuration and statistics |
| `GET /` | Static overview page |

Authenticate with `?token=YOUR_TOKEN` or an `Authorization: Bearer YOUR_TOKEN` header. Responses match a normal run's results.

## Other Actors you might need

<!-- RECOMMENDED:START (generated by apify-actor-forge/tools/recommend.py; edits inside are overwritten) -->

| Actor | What it adds |
|---|---|
| **[YouTube Transcript & Metadata Extractor](https://apify.com/dz_omar/youtube-transcript-metadata-extractor?fpr=smcx63)** | Timestamped transcripts, full metadata & comments from any video or Short, also as a live API |
| **[Skool Scraper Pro](https://apify.com/dz_omar/skool-scraper-pro?fpr=smcx63)** | Skool communities by keyword: courses, lessons, posts, comments & video downloads |
| **[TikTok Transcript & Video Scraper](https://apify.com/dz_omar/tiktok-video-downloader?fpr=smcx63)** | SRT, Stats & No Watermark |
| **[Ultimate Screenshot](https://apify.com/dz_omar/ultimate-screenshot?fpr=smcx63)** | PNG, PDF, MP4 & GIF, 131 Devices |
| **[Website Screenshot](https://apify.com/dz_omar/screenshot?fpr=smcx63)** | Full-page website screenshots with custom viewports and cookie authentication |

<!-- RECOMMENDED:END -->

## Frequently asked questions

### When should I turn unique file names off?

When you download a single file, set a custom `fileName` for every URL, intentionally want to overwrite, or need the exact original name.

### Why are my files overwriting each other?

Make sure `uniqueFileNames` is `true` (the default).

### How do I download protected files?

Pass the required headers (e.g. `Authorization`, `User-Agent`) or cookies for resources your own account can access.

### Can it handle very large files?

Yes — downloads are streamed, so file size isn't limited by memory; watch the run timeout for very large files.

### What happens when one download fails?

It's reported with error details and retry information, and the rest of the batch continues.

### Is it legal to download files with this Actor?

Download only content you have the right to access and store, and respect copyright, licenses and each site's terms. You are responsible for how you use it. This is not legal advice.

### Can I use Universal Downloader in Make, Zapier, n8n or my own code?

Yes — through Apify's integrations, the Apify API and client libraries, or the HTTP API mode.

## Support

- 🌐 **Website:** [flowextractapi.com](https://flowextractapi.com)
- 📧 **Email:** [support@flowextractapi.com](mailto:support@flowextractapi.com)
- 💬 **GitHub:** [FlowExtractAPI](https://github.com/FlowExtractAPI)
- 💼 **LinkedIn:** [flowextract-api](https://www.linkedin.com/in/flowextract-api/)
- 🐦 **X (Twitter):** [@FlowExtractAPI](https://x.com/FlowExtractAPI)
- 📱 **Facebook:** [flowextractapi](https://www.facebook.com/flowextractapi)
- 🎵 **TikTok:** [@flowextractapi](https://www.tiktok.com/@flowextractapi)

## Legal & compliance

- **Your rights only** — download content you are authorized to access and store.
- **Rate limiting** — files are processed one at a time with back-off.
- **Data protection** — files are stored only in your own Apify storage.
- **Commercial use** — suitable for automation and archiving workflows.
- Respect copyright, content licenses and each source's terms.

---

*Universal Downloader — by FlowExtract API. Turn any website into structured data.*
