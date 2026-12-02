# ads

| File | URL the launcher loads | Does |
| --- | --- | --- |
| `app.html` | `/ads/app` | Aditude Cloud Wrapper, one 300x250 slot |
| `consent.html` | `/ads/consent` | InMobi CMP only; the launcher shows it full size |
| `cmp.js` | | CMP tag shared by both pages |

The launcher only allows those two exact URLs, so the host must serve them without a redirect
(no `/ads/app` -> `/ads/app/` or `/ads/app.html`).

`ads.txt` belongs at the root of polyfrost.org, not here.
