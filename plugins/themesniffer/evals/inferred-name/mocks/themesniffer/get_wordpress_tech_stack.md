---
expect:
  url: string
---

Tech stack for https://quillandink-press.com/ (checked 2026-10-03T12:00:00.000Z).
WordPress: yes, confidence medium.
Theme: Inkwell Pro.
Plugins (1): Yoast SEO.
Plugin detection reads the front end only: asset paths, plus the HTML comments and generator tags SEO, cache and builder plugins print. Plugins that leave no trace in the page stay invisible to any external scanner.

Structured result:
{
  "success": true,
  "url": "https://quillandink-press.com/",
  "checkedAt": "2026-10-03T12:00:00.000Z",
  "isWordPress": true,
  "confidence": "medium",
  "theme": {
    "name": "Inkwell Pro",
    "slug": "inkwell-pro",
    "inRepo": false,
    "nameSource": "slug"
  },
  "plugins": [
    {
      "slug": "wordpress-seo",
      "name": "Yoast SEO",
      "category": "SEO",
      "known": true,
      "premium": false,
      "evidence": "plugin folder"
    }
  ],
  "hosting": null,
  "cdn": null,
  "server": "nginx",
  "poweredBy": "PHP/8.2.20",
  "performance": {
    "score": 81,
    "grade": "Good",
    "serverResponseMs": 180,
    "ttfbRating": "fast"
  },
  "security": {
    "https": true,
    "hsts": true,
    "csp": false,
    "xFrameOptions": true,
    "xContentTypeOptions": true
  }
}
