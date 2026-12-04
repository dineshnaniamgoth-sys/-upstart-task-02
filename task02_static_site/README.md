# Task 02 — Deploy a Static Site with a CDN

This is a complete, responsive static website made with HTML, CSS, and JavaScript. It is ready to deploy on **Cloudflare Pages** (free plan).

## Files
- `index.html` — website content
- `styles.css` — responsive styling
- `script.js` — mobile navigation
- `_headers` — deliberate cache and security headers for Cloudflare Pages
- `assets/favicon.svg` — site icon

## Deploy using Cloudflare Pages (free)

1. Extract this ZIP file.
2. Sign in to GitHub and create a new public repository named `upstart-task-02`.
3. In the repository, choose **Add file → Upload files**.
4. Upload the contents inside the extracted `task02_static_site` folder. Make sure `index.html` and `_headers` are in the repository root (not inside an extra nested folder).
5. Commit the files.
6. Sign in at https://dash.cloudflare.com/ and create a free account if needed.
7. Open **Workers & Pages → Create → Pages → Connect to Git**.
8. Connect GitHub and select `upstart-task-02`.
9. For a plain HTML site, choose **None** as the framework preset. Leave the build command blank. Set the build output directory to `/` (or `.` if the dashboard requires a relative path).
10. Click **Save and Deploy**.
11. Wait for deployment to finish. Open the `https://<your-project>.pages.dev` URL shown by Cloudflare.
12. Test the URL in a private/incognito browser window. It should open without signing in and use HTTPS.

## Cache strategy

The `_headers` file sets:
- HTML (`/*`): `Cache-Control: public, max-age=0, must-revalidate` so visitors revalidate the page and receive updates.
- Versioned/static assets (`/assets/*`): `public, max-age=31536000, immutable` so browsers can cache them for one year.
- CSS and JavaScript: one day, with revalidation, so changes become available without long stale periods.

Cloudflare Pages serves the site through its global edge network/CDN. The browser cache rules above are configured deliberately for the requested task. If you change an asset while keeping the same filename, clear/purge caches or change the filename; long-lived immutable caching is best for files whose names change when their content changes.

## Before submitting to UpStartInterns

1. Copy your real public `https://...pages.dev` address.
2. Open it in a private/incognito window to confirm it works without login.
3. Paste the live URL into the UpStartInterns **Link to your work** field and submit for review.

**Important:** Do not submit the GitHub repository URL or this ZIP file as the final work link. Submit the deployed HTTPS website URL.

## Troubleshooting
- **404 / Not Found:** Confirm `index.html` is in the repository root.
- **Build failed:** Select `None` for framework; leave build command empty; set output directory to `/` or `.` as accepted by the dashboard.
- **Old CSS or JS appears:** Hard-refresh the browser. If needed, update the asset filename and the matching reference in `index.html`.
- **Custom domain:** Optional. The free `pages.dev` subdomain satisfies the public HTTPS URL requirement; add your own domain only if you own one.
