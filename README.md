# Grand Reflection app page

The front door for the Grand Reflection houseboat owners' and managers' app at https://grandreflectionlp.com.

`index.html` shows the Google Apps Script web app full screen (so Google's "created by a Google Apps Script user" bar doesn't appear) and passes the personal code from each link (`?k=...`) to it. No owner data or codes live here; the personal links are on the Owners tab of the "Grand Reflection App" Google Sheet.

- Hosting: GitHub Pages from the `main` branch, custom domain in `CNAME`.
- DNS (grandreflectionlp.com): four A records for the bare domain to GitHub Pages (185.199.108.153, 185.199.109.153, 185.199.110.153, 185.199.111.153) and a CNAME `www` -> `mattbaros1.github.io`.
- The app itself (code, sheet, photos) is in the grandreflectionlp Google account. Its Apps Script `doGet` must allow framing (`XFrameOptionsMode.ALLOWALL`) for this page to work.
- If the Apps Script deployment URL ever changes, update `APP` in `index.html`.
- `boat/` is the public boat page (photos, floor plans, weeks, costs) at https://grandreflectionlp.com/boat. It is separate from the app page and doesn't affect it.
