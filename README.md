# MIGC Limited Website — Upgrade v2

## What is included
- Modern responsive corporate homepage, navigation, branding placeholder and locally bundled original illustrative SVG art (not photographs).
- Profile-listed projects **explicitly labelled unverified**; no client photographs or endorsements invented.
- Services/projects rendered from Cloudflare D1 when available, with safe static fallback.
- Contact links and enquiry form; form only saves enquiries when the backend is deployed with D1.
- SEO: title, description, canonical, Open Graph, organisation structured data, sitemap, robots, favicon.
- Cloudflare Worker + Static Assets, D1 storage, Cloudflare Access-protected administrator and enquiry viewer.

## Important deployment caution
**Do not simply replace the existing GitHub files or deploy this package directly to the live Worker before configuring D1 and Cloudflare Access.** Your existing Cloudflare GitHub integration may deploy commits automatically. Prepare on a NEW BRANCH first and test on a separate staging Worker. Only migrate the production Worker when ready. This package is source code, not an already deployed upgrade.

## 1. Cloudflare D1
Create a database named `migc-website-db` in Cloudflare D1. Copy its database ID into `wrangler.toml`. Run `npm install` and `npx wrangler login`, then `npm run db:migrate` (requires D1 binding configured and appropriate Cloudflare account access). The SQL migration creates `content` and `enquiries` tables.

## 2. Secure admin authentication — REQUIRED BEFORE DEPLOYMENT
In Cloudflare Zero Trust → Access → Applications, create a self-hosted application covering **https://migc.com.ng/admin** and **https://migc.com.ng/api/admin/*** (use a path rule covering the entire /api/admin/ prefix). Restrict access to your own approved identity, ideally with MFA. Copy your Access team domain and the application AUD tag to `ACCESS_TEAM_DOMAIN` and `ACCESS_AUD` in `wrangler.toml`. If multiple Access applications are used, ensure the AUD corresponds to the one signing JWTs for the admin API; ideally configure a single application with both protected paths. The Worker independently verifies Access JWT signatures and audience. Without configured valid JWT verification, admin returns 401.

**Protect `/admin.js` as well if its source visibility matters.** It contains no secrets. Do not put passwords or API keys in frontend files. Avoid broad email-domain Access policies.

## 3. Worker deployment
This is a Cloudflare Worker Static Assets deployment, not a conventional Pages build. With Node.js installed, run `npm install` and `npx wrangler deploy` from this folder after staging and validating bindings. In Cloudflare Workers, keep your existing custom domain attached to the intended Worker. Test staging first; do not create a competing custom-domain route. Note that the current GitHub auto-build may need its build command configured to `npm ci && npx wrangler deploy` (requires authentication in CI) or use Cloudflare's supported Workers Builds with appropriate config. Confirm the deployment mode and build logs before merging.

## 4. Email forwarding — separate setup, not created by this package
In Cloudflare → migc.com.ng → Email → Email Routing, enable routing, verify `contact.migcltd@gmail.com` as destination, create custom address `contact@migc.com.ng` forwarding to that Gmail address. Cloudflare may create MX and SPF records; review existing email records first. Test by sending from an unrelated mailbox. Do not publish `contact@migc.com.ng` on the site until confirmed. Routing is inbound only; outbound send-as requires a separate mail provider.

## 5. Media and logo
The bundled SVG mark is an **original placeholder**, not an extracted company logo. Replace `public/assets/brand-mark.svg` with a confirmed company-owned official logo and update the HTML path. `solar-illustration.svg` is original illustrative artwork. To add actual project photographs, obtain ownership/permission, upload approved files to an appropriate public Cloudflare R2 bucket or another trusted HTTPS asset host, and set `image_url` in the admin project JSON. R2 is NOT provisioned by this package; secure upload and image management is not yet implemented.

## 6. Enquiries and operational limits
Enquiries are stored in D1 and viewed via the protected admin. They are not automatically emailed. Add Turnstile and server-side verification, and an abuse/rate-limit control before broadly advertising the form; honeypot and validation alone are insufficient against spam. Add a privacy notice, retention policy and deletion workflow before collecting customer enquiries at scale. D1, Worker and R2 have usage limits and possible charges depending on plan.

## 7. SEO launch
Submit `https://migc.com.ng/sitemap.xml` to Google Search Console after verifying domain ownership. Replace illustrative media with approved real photos and verify project claims. Add social preview imagery only after preparing approved brand assets.

## 8. Local preview
`npm install && npx wrangler dev` can serve the site; the D1 binding and Access JWT verification need correct environment setup. The public site has fallback content if D1 is empty/unavailable, but enquiry submission will not work without the database.
