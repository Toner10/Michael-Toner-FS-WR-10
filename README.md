# Michael-Toner-FS-WR-10

College football recruiting profile site, hosted on GitHub Pages:
**https://toner10.github.io/Michael-Toner-FS-WR-10/**

## Admin access

Click the gear icon (⚙) at the bottom of the site and log in with the admin
password to:

- Add or delete highlight videos (YouTube/Hudl links) — first video listed becomes the featured clip
- Post or delete recruiting updates/messages (shows in the "Updates" section)
- Edit measurables, bio, season stats, awards, and college interest

The current password is set in `index.html` (search for `var PASS =`).
Change it any time by editing that line, saving, and pushing — it takes
effect on the next page load.

## Make edits persist for every visitor (required for daily uploads)

Right now the site can run in two modes:

- **No database connected (default):** admin changes only last for your
  current browser tab/session and reset on refresh — fine for testing, not
  for real daily use.
- **Firebase connected:** changes save instantly and are visible to every
  visitor, from any device, any time you log in — this is what you want for
  posting videos/updates daily.

To turn on persistent storage (free, no credit card):

1. Go to https://console.firebase.google.com
2. Create a project (Analytics can be skipped)
3. Build → Realtime Database → Create Database → pick any region → **Start in test mode**
4. Rules tab → paste `{"rules":{".read":true,".write":true}}` → Publish
5. Project Settings (gear icon) → scroll down → click the Web icon `</>` → register the app
6. Copy the `firebaseConfig` values shown and paste them into `index.html` in place of the `PASTE_YOUR_..._HERE` placeholders (near the top of the `<script>` block)
7. Commit and push — the site will now save every add/delete permanently

> Test-mode database rules are open read/write to anyone with the URL. That's
> fine for a personal recruiting site, but don't put anything sensitive in
> it. Tighten the rules later if you want extra protection.

## QR code

`qr-code.png` in the repo root is a scannable QR code that links to the live
site — it's also shown in the "Share This Profile" section at the bottom of
the page with a download button. If the site's URL ever changes (e.g. a
custom domain), regenerate it and replace `qr-code.png`.
