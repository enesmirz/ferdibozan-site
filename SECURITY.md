# Security deployment notes

- Enforce HTTPS and verify HTTP-to-HTTPS redirects.
- Enable HSTS only after HTTPS is confirmed across all subdomains.
- Deploy a restrictive Content-Security-Policy suited to actual loaded resources. The personal stylesheet currently references Google Fonts; allow `fonts.googleapis.com` and `fonts.gstatic.com` or self-host the fonts.
- Keep directory listing disabled and prevent access to deployment files, backups, source maps and environment files.
- Keep hosting software and dependencies patched.
- Verify TLS versions, certificates, response headers, cookie flags and exposed ports with authorised testing tools.
- Review the sample rules for compatibility before enabling them.

No live server penetration test was run as part of this static-site build.
