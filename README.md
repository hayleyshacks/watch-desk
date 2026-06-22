# WatchDesk — Static web pages for Apple submission

Apple App Review **rejects** any app whose Privacy Policy URL or Support URL returns a non-200 response. These two pages must be live before submission.

## Files

| File | Must be live at |
|---|---|
| `privacy.html` | `https://luxurytime.co.za/watchdesk/privacy` |
| `support.html` | `https://luxurytime.co.za/watchdesk/support` |

The URLs above match what's registered in App Store Connect — see `../APP_STORE_LISTING.md` §7.

## Email to send the web team

> Hi — please can you publish the three attached HTML files on the existing `luxurytime.co.za` site at:
>
> - `/watchdesk/privacy` → privacy.html
> - `/watchdesk/support` → support.html
> - Use 404.html as the **server's 404 page for the /watchdesk/ path** (or the whole site if simpler) — so any mistyped URL under `/watchdesk/…` lands on a branded "page not found" instead of a default Apache/Nginx error.
>
> They are self-contained (inline CSS, no dependencies). Pretty URLs without `.html` would be ideal but `.html` is fine if simpler.
>
> They need to be live and returning 200 before we submit the WatchDesk iOS app to Apple — Apple's reviewers fetch these as part of the review and will reject the app if either 404s.
>
> No sub-domain needed; the existing main site is fine.
>
> Thanks!

## Verifying once deployed

```bash
curl -sI https://luxurytime.co.za/watchdesk/privacy | head -1
curl -sI https://luxurytime.co.za/watchdesk/support | head -1
# both should return: HTTP/2 200
```

## Updating

If the legal copy changes inside the app (`apps/ios/www/index.html` → `LEGAL_DOCS.privacy.body`), regenerate `privacy.html` to match. Apple expects the in-app and web versions to be substantively identical.
