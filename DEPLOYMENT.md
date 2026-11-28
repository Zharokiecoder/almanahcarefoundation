# Deployment Guide: cPanel (Frontend) + Render (Backend)

## Architecture

```
almanahcarefoundation.org  →  cPanel (static HTML/CSS/JS)
https://<app>.onrender.com →  Render (Node.js API + Admin dashboard)
```

---

## Step 1 — Replace the API URL placeholder

Before uploading anything, replace `https://RENDER_APP_URL` in all `dist/` HTML files with your actual Render URL.

After creating your Render service (Step 2), run this in PowerShell from the project root:

```powershell
$renderUrl = "https://your-app-name.onrender.com"
Get-ChildItem dist\*.html | ForEach-Object {
  (Get-Content $_.FullName) -replace 'https://RENDER_APP_URL', $renderUrl | Set-Content $_.FullName
}
```

---

## Step 2 — Backend on Render

### a. Push to GitHub
Push this repository to GitHub. Never commit `.env` or `data/` — both are gitignored.

### b. Create Render Web Service
At [render.com](https://render.com): **New → Web Service** → connect the repo.
- **Runtime:** Node
- **Build command:** `npm install`
- **Start command:** `npm start`
- **Instance type:** Free (or Starter to avoid cold starts)

### c. Set Environment Variables

| Key | Value |
|-----|-------|
| `PUBLIC_BASE_URL` | `https://<your-service>.onrender.com` |
| `SHEETS_SPREADSHEET_ID` | Google Sheet ID (see Step 3) |
| `GOOGLE_SERVICE_ACCOUNT_JSON` | Full contents of service account key JSON |
| `PAYSTACK_SECRET_KEY` | From Paystack dashboard |
| `FLUTTERWAVE_SECRET_KEY` | From Flutterwave dashboard |
| `FLUTTERWAVE_WEBHOOK_HASH` | Secret hash set in Flutterwave dashboard |
| `ADMIN_USERNAME` | Your admin username |
| `ADMIN_PASSWORD` | **A strong password — required** |
| `NODE_ENV` | `production` |

### d. Configure Payment Webhooks (after deploy)
```
Paystack webhook URL:    https://<render-url>/api/webhooks/paystack
Flutterwave webhook URL: https://<render-url>/api/webhooks/flutterwave
```

### e. Admin Dashboard
Access the admin dashboard at:
```
https://<your-render-url>/admin
```
Log in with `ADMIN_USERNAME` and `ADMIN_PASSWORD`.

---

## Step 3 — Google Sheets Data Store (Production)

1. Create a spreadsheet at [sheets.new](https://sheets.new). Name it `Almanah Website Data`.
2. Copy the **spreadsheet ID** from the URL (the string between `/d/` and `/edit`).
3. Go to [Google Cloud Console](https://console.cloud.google.com):
   - Create a project → Enable the **Google Sheets API**
   - Create a **Service Account** → Download the JSON key
4. Share the spreadsheet with the service account email as **Editor**.
5. Paste the JSON key into `GOOGLE_SERVICE_ACCOUNT_JSON` on Render.
6. Confirm logs show `Data store: google-sheets` on boot.

---

## Step 4 — Frontend on cPanel

The `dist/` folder is now **100% self-contained** (contains all HTML pages, `.htaccess`, `robots.txt`, `css/`, `images/`, and logos).

### a. What to upload to `public_html/`

Upload all files and folders inside `dist/` directly into your cPanel `public_html/`:

```
dist/
├── .htaccess
├── robots.txt
├── index.html
├── about.html
├── programs.html
├── events.html
├── impact.html
├── contact.html
├── privacy.html
├── terms.html
├── logo.jpeg
├── hero-image.jpg
├── css/
│   └── style.css
└── images/
    └── (all images)
```

### b. How to upload via cPanel File Manager

1. In your local project directory, zip the contents of `dist/` (or select all items inside `dist/`).
2. Log in to cPanel → **File Manager** → open `public_html/`.
3. Click **Upload** → upload your zip or files.
4. If you uploaded a zip, click **Extract** into `public_html/`.
5. Ensure `.htaccess` is uploaded (turn on "Show Hidden Files" in cPanel File Manager Settings).

### c. Verify `.htaccess`
Make sure the `.htaccess` file is visible (enable "Show Hidden Files" in cPanel File Manager).

---

## Step 5 — Custom Domain (optional)

In Render: **Settings → Custom Domains** → add `almanahcarefoundation.org`.
In cPanel / your domain registrar: set the DNS records Render shows you, or point your domain A record to your cPanel server IP.

---

## Local Development

```bash
npm install
npm start   # runs at http://localhost:3000
```

No env vars needed locally — data falls back to JSON files in `data/`.

---

## Notes

- **Free-tier cold starts:** Render spins down after ~15 min idle; first visit takes 30–60s. Upgrade to Starter tier to avoid this.
- **Admin sessions:** Sessions are in-memory and reset on server restart. This is fine for the free tier.
- **Social links:** Instagram and Twitter links in the footer currently point to `#`. Update them in `views/partials/footer.ejs` (backend) and `dist/*.html` (frontend) with real URLs.
- **Donation status page:** `/donation/status` is served by Render (it needs server-side state). Payment providers redirect to `https://<render-url>/donation/status` automatically via callbacks.
