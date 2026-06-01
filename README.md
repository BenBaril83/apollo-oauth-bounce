# apollo-oauth-bounce

A one-page static "redirect bouncer" for using a **Reddit web-app API key** with
**Apollo-Reborn** on iOS.

Reddit web-app keys only accept an `https://` redirect URI, but Apollo needs the
OAuth callback to return to the app via a **custom URL scheme**
(`custom://reddit-oauth`). This page sits at your `https://` redirect URI,
catches Reddit's callback, and instantly forwards the entire query string
(`code` + `state`, or `error` + `state`) to the custom scheme so iOS hands
control back to Apollo.

```
Reddit  ──►  https://<you>.github.io/apollo-oauth-bounce/?code=...&state=...
                          │  (this page)
                          ▼
                custom://reddit-oauth?code=...&state=...  ──►  Apollo
```

## Whether this works

This depends on Apollo accepting an inbound `custom://` callback even though the
`redirect_uri` it sent to Reddit was `https://`. If after Reddit's approval
screen Apollo catches the code, you're done. If it errors or hangs, Apollo is
scheme-locked to the redirect URI and the bouncer can't rescue a web-app key —
you'd need an installed-app credential instead. It costs ~5 minutes to find out.

## Setup

### 1. Pick your custom scheme
Default is `custom`, giving `custom://reddit-oauth`. If you change it, edit the
`SCHEME` constant in `index.html` **and** use the same value when patching the IPA.

### 2. Host on GitHub Pages
See the steps below. You'll get a URL like:
`https://<your-username>.github.io/apollo-oauth-bounce/`

### 3. Register the scheme in the Apollo IPA
```
./patch.sh Apollo.ipa --url-schemes custom
```
(or fork Apollo-Reborn and run the **Actions → Patch IPA** workflow)

### 4. Set the redirect URI in BOTH places — they must match exactly
- **Reddit app settings** → redirect uri = `https://<your-username>.github.io/apollo-oauth-bounce/`
- **Apollo → Settings → Custom API → Redirect URI** = the same string

Also set your **Reddit API Key** (client ID) and **User Agent** in Apollo to
match the app the key came from.

### 5. Log in
Run the Reddit login in Apollo once. Watch what happens after you approve.

## Security notes
- The authorization `code` passes through this page in the URL. It's single-use
  and short-lived, but still a credential. This page does the redirect entirely
  client-side, sets `referrer: no-referrer`, and logs nothing.
- Host it **yourself**. Don't point your redirect URI at someone else's hosted
  helper — that hands them your callback.
- The full query string (including `state`) is forwarded untouched so Apollo's
  CSRF/state check still passes.

## Files
- `index.html` — the bouncer page
- `.nojekyll` — tells GitHub Pages to serve files verbatim
