# Electro Pass landing site

Static HTML/CSS site in the same warm paper + ink style as the app. Nothing here
needs a build step — upload the folder to any static host.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | Landing page |
| `download.html` | Download + install page |
| `security.html` | Public security whitepaper (honest algorithm/KDF details) |
| `about.html` | Public maintainer identity and contact page |
| `styles.css` | Shared theme (used by all pages) |
| `apk/electro-pass.apk` | The APK currently offered for download |
| `_headers` | Correct APK MIME type on Netlify / Cloudflare Pages |
| `.htaccess` | Same, for Apache hosts |

## Adding or replacing APKs

1. Put your APK in `apk/`.
2. In `download.html`, point the **Download APK** button at that file:

   ```html
   <a class="btn btn--primary btn--wide" href="apk/your-file.apk" download>
   ```

3. Update the filename, size and SHA-256 shown on the page. Get the hash with:

   ```powershell
   Get-FileHash .\apk\your-file.apk -Algorithm SHA256
   ```

To offer several builds, duplicate the first `.download-card` block and change
the title, filename and hash. The cards sit in a two-column grid and stack
automatically on phones.

## Deploying

- **Netlify / Cloudflare Pages / GitHub Pages:** drag and drop this folder.
- **Apache:** upload it as-is; `.htaccess` handles the APK MIME type.
- Open `index.html` locally too — relative links work from `file://`.

The current `apk/electro-pass.apk` is the **release** build produced by
`flutter build apk --release --no-pub` — 55 MB instead of the 178 MB debug APK.
It is still signed with Flutter's default debug key (see
`android/app/build.gradle.kts`). Add your own release signing config before
publishing widely.
