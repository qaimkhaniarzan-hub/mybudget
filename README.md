# MyBudget (GitHub Pages + Google Sheets Auto-Sync)

A clean, zero-backend family budgeting web app built with HTML5, CSS3, and vanilla JavaScript. Hosts 100% free on GitHub Pages and automatically syncs across devices using a free Google Sheet + Apps Script.

## 1. Deploy to GitHub Pages
1. Upload all files in this folder (including `.github/workflows/deploy.yml`) to a new GitHub repository.
2. Go to **Settings → Pages → Build and deployment → Source** and choose **GitHub Actions**.

## 2. Enable Free Automatic Sync (3 minutes)
1. Create a new blank **Google Sheet**.
2. Click **Extensions → Apps Script**.
3. Delete any default code and paste the contents of `google-apps-script/Code.gs`.
4. Click **Deploy → New deployment**:
   - Select type: **Web app**
   - Execute as: **Me**
   - Who has access: **Anyone**
5. Click **Deploy**, authorize it, and copy the **Web app URL** (ends with `/exec`).
6. Open your live MyBudget site, switch to **Parent Mode** (default PIN: `1234`), open **Cloud Sync & Backup**, paste the URL, and click **Save & Sync Now**.

Repeat step 6 on any other device (like your phone or your parents' phones)—changes now sync automatically every 10 seconds.
