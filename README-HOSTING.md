# iTEST Website — Setup & Hosting Guide

This is a responsive, bilingual (English/French) static website for iTEST.

## Files
- `index.html` — website content and structure
- `styles.css` — layout, colors, typography and responsive styling
- `script.js` — EN/FR language selector and mobile navigation
- `assets/itest-logo.webp` — supplied iTEST logo

## Before publishing
1. Open `index.html` and replace `REPLACE_WITH_YOUR_EMAIL` in the `mailto:` link with the real business email address.
2. In the contact panel, replace the reminder text with your approved business email, phone number, or other contact details.
3. Review every service description and confirm it accurately reflects the services you are ready to offer.
4. If you have approved project photographs, replace or supplement the abstract hero graphic. Do not publish customer, vehicle, facility or prototype images without permission.
5. Update the page title and meta description if you want a different search-engine positioning.

## Preview on your computer
The simplest way:
- Extract the ZIP.
- Open `index.html` in a modern browser.

For a local development server, open a terminal in this folder and run:
`python -m http.server 8000`
Then visit `http://localhost:8000`.

## Free hosting option A: GitHub Pages
1. Create or sign in to a GitHub account.
2. Create a new **public** repository, for example `itest-website`.
3. Upload the contents of this folder to the repository root. `index.html` must be at the root, not inside another nested folder.
4. Open the repository's **Settings → Pages**.
5. Under Build and deployment, select **Deploy from a branch**.
6. Select branch `main` and folder `/ (root)`, then save.
7. GitHub will publish the site and show its default `github.io` address.
8. In the Pages settings, enter your custom domain, for example `www.yourdomain.com`. Use your actual domain.
9. Follow GitHub's current DNS instructions shown there. At GoDaddy, open your domain's DNS management and add the exact records GitHub requests. Commonly, `www` uses a CNAME to your GitHub Pages hostname, while the apex/root domain uses GitHub's listed A records. Do not guess or add duplicate conflicting records.
10. After DNS has propagated, enable **Enforce HTTPS** in GitHub Pages settings.

Official guide: https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site

## Free hosting option B: Cloudflare Pages
1. Create/sign in to Cloudflare.
2. Create a Pages project and connect the GitHub repository, or use the direct upload option if available in your account.
3. For a plain static site, no build command is required. Set the output directory to the repository root (`/`) if requested.
4. Deploy and test the generated `pages.dev` address.
5. In the Pages project, open **Custom domains** and add your domain or subdomain.
6. Follow the exact DNS instructions shown by Cloudflare. If your DNS is still managed at GoDaddy, add the records Cloudflare provides in GoDaddy DNS. Alternatively, you can move DNS management to Cloudflare by changing nameservers at GoDaddy, but that is optional and requires careful migration of any existing email or website DNS records.
7. Wait for DNS and SSL provisioning, then test both the root domain and `www` version.

Official guide: https://developers.cloudflare.com/pages/configuration/custom-domains/

## Important GoDaddy notes
- You do not need to transfer your domain away from GoDaddy.
- You can keep domain registration at GoDaddy and point DNS to a free host.
- Before changing DNS, take a screenshot or export the existing DNS records.
- If you use email on this domain, preserve all MX, SPF, DKIM and DMARC records. Do not delete mail-related DNS records when connecting the website.
- DNS changes can take time to propagate. Test in a private browser window after the host reports the domain is configured.
- Avoid having conflicting A or CNAME records for the same hostname.

## Updating the website later
Edit the HTML, CSS or JavaScript files, then upload/commit the changes to the GitHub repository. GitHub Pages or Cloudflare Pages will publish the updated static site automatically.

## Current limitations / future improvements
- The contact email is a placeholder until you add your real business email.
- This is a static website; it does not include a server-side contact form, CRM, analytics or a content-management system.
- Google Fonts are loaded from Google Fonts when a visitor has internet access. The site still has fallback fonts if that service is unavailable.
- Add a privacy notice and cookie/analytics disclosures if you later add analytics, tracking, embedded third-party tools or forms that collect personal information.
- Spanish can be added later by extending the translations object in `script.js` and adding a third language button in `index.html`.
