# Modern-Portfolio

[View the portfolio](https://jigishmodi.com/)

## Hosting and DNS

GitHub Pages publishes the root of `main`. Keep `jigishmodi.com` in the repository’s `CNAME` file and in the Pages custom domain setting.

Manage DNS records in Cloudflare. GoDaddy handles domain registration and renewal.

- Keep the four root A records pointed at GitHub Pages and the `www` CNAME pointed at `jsbucks.github.io`. Use **DNS only** for both.
- Preserve the GitHub Pages verification record, payment link and contact email records when editing DNS.
- Manage other applications on their own subdomains, separately from the Pages custom domain.

After DNS changes, check that [the homepage](https://jigishmodi.com/) loads over HTTPS and [www](https://www.jigishmodi.com/) redirects to it. Open the work and contact pages to check navigation and assets.
