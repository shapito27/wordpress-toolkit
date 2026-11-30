---
error: true
expect:
  url: string
---

Could not determine whether https://saltmarsh-yoga.com/ runs WordPress.
Cloudflare could not get an answer from the site's own server (HTTP 520), so we could not check it for WordPress. The server may be down, or it may be refusing requests from our servers while still serving normal visitors - opening the site in your browser will tell you which. Our Chrome extension reads the page in your own browser, which the block does not apply to.

Structured result:
{
  "success": true,
  "url": "https://saltmarsh-yoga.com/",
  "checkedAt": "2026-10-03T12:00:00.000Z",
  "isWordPress": null,
  "confidence": "unknown",
  "blocked": false,
  "blockedBy": null,
  "status": 520,
  "reason": "origin-down",
  "note": "Cloudflare could not get an answer from the site's own server (HTTP 520), so we could not check it for WordPress. The server may be down, or it may be refusing requests from our servers while still serving normal visitors - opening the site in your browser will tell you which. Our Chrome extension reads the page in your own browser, which the block does not apply to.",
  "signalCount": 0
}
