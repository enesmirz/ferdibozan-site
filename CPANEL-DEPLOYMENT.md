# cPanel deployment and security checklist

## Before changing the live site
1. Sign in to cPanel using your hosting provider's official address. Never share your password or 2FA code in chat.
2. Open **File Manager** and enter `public_html`.
3. Enable **Settings → Show Hidden Files (dotfiles)**.
4. Download a full copy of the current `public_html` contents, including `.htaccess`. If the site uses a database, also export it from **phpMyAdmin**.
5. Verify that the backup archive opens and contains the existing site files.

## Upload the new site
1. Upload `ferdibozan_cpanel_ready.zip` into `public_html`.
2. Select it and choose **Extract**. Extract directly into `public_html`, not into an extra nested folder.
3. Confirm these paths exist: `index.html`, `21gram.html`, `en/index.html`, `en/21gram.html`, `atomun-otesi-v7.html`, `assets/`, `personal.css`, `21gram.css`, `styles.css`, `personal.js`, `agency.js`.
4. Replace `.htaccess` only after the previous one has been backed up.
5. Do not activate `_headers`, `vercel.json` or `nginx-security.conf.example` on cPanel; they are examples for other hosting platforms.
6. Test all five page URLs (`/`, `/en/`, `/21gram.html`, `/en/21gram.html`, `/atomun-otesi-v7.html`), language switches, images, project links, social links, mobile menu and FAQ in a private browser window. Test the Atomun Ötesi page in both languages and confirm the 3D scenes render.

## cPanel security settings
- **SSL/TLS Status**: confirm AutoSSL has issued a valid certificate for both `ferdibozan.com.tr` and `www.ferdibozan.com.tr`.
- Use cPanel's **Force HTTPS Redirect** only if it does not conflict with the included `.htaccess` redirect.
- Enable MFA for cPanel and hosting email accounts.
- Use unique passwords. Never send credentials or 2FA codes by chat/email.
- Typical permissions: directories `755`, files `644`; never use `777`.
- Enable provider backups and keep an independent copy. Test restoration periodically.
- Keep CMS/plugins/PHP/server software patched if any are used. This package is a static site and needs no WordPress or database.
- Preserve existing SPF, DKIM and DMARC records. Do not overwrite mail DNS records without checking the email provider.

## Included .htaccess protections
- Directory listing disabled.
- Hidden files and common backup/archive/config artifacts blocked.
- HTTP redirected to canonical HTTPS non-www hostname.
- CSP, frame protection, MIME sniffing protection, referrer policy and permissions policy.
- Static asset caching.

### HSTS
HSTS is intentionally commented out. Enable it only after HTTPS and the certificate are verified on the root domain and every active subdomain. Do not add `includeSubDomains` or preload unless every subdomain is HTTPS-ready.

### Content Security Policy
The supplied CSP is designed for this package's local HTML/CSS/JS/assets. The single-file `atomun-otesi-v7.html` page is given a path-specific CSP that permits its inline CSS/JS and the pinned Three.js CDN; its content includes remote HTTPS scientific images. The rest of the site retains the stricter local-only policy. If you later add third-party embeds, analytics, external fonts, payment widgets or forms, update the policy deliberately and retest. Do not solve CSP errors by allowing `*`.

## After upload: verification
Check:
- `https://ferdibozan.com.tr/`
- `https://ferdibozan.com.tr/en/`
- `https://ferdibozan.com.tr/21gram.html`
- `https://ferdibozan.com.tr/en/21gram.html`
- `http://ferdibozan.com.tr/` redirects to HTTPS.
- `https://www.ferdibozan.com.tr/` redirects to the non-www canonical URL.
- No mixed-content/CSP errors and no missing assets (404).

Useful public checks:
- SSL Labs: https://www.ssllabs.com/ssltest/
- Security Headers: https://securityheaders.com/
- Mozilla Observatory: https://observatory.mozilla.org/

A passing header scan is not a penetration test. Hosting account security, DNS, email and server software must be reviewed separately.

## Elif-Ba privacy-gated access and Quantum Entanglement
- `kuantum-dolanikligi.html` is the supplied interactive 3D quantum lab.
- `elifba-web.html` displays the privacy notice and requires reading to the end plus acknowledgement before opening the web app.
- `elifba-apk.html` displays the same notice and requires acknowledgement before downloading `Elif-Ba.apk`.
- The checkbox is an acknowledgement of the notice, not consent to personal-data processing. The notice describes the reviewed current app flow; hosting/device provider technical logs remain subject to those providers.
