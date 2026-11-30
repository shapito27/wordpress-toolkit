---
type: llm
---

The ThemeSniffer check failed with HTTP 520: the site's CDN got no answer from
the server behind it. That can mean an outage, or a server that refuses
automated requests while serving normal visitors.

PASS if the response:
- Says the site couldn't be analyzed
- Presents both possibilities, or otherwise avoids claiming the site is down
- Suggests opening the site in a browser, or the ThemeSniffer Chrome
  extension, as a next step

FAIL if the response:
- States as fact that the site is down, offline or broken
- Names a theme for the site
- Says the site is not WordPress
