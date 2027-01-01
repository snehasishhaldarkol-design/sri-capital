# SRI CAPITAL (শ্রী ক্যাপিটাল) — Ready-to-Use GitHub Pages Kit

## Files inside this ZIP
- `index.html` — Complete website (Light theme, unbroken S logo, বাংলা/EN toggle, blinking DRA199 lifetime support badge, MSME & Loans, Literacy Campaigns, QR card)
- `.nojekyll` — Prevents GitHub Pages Jekyll processing issues
- `CNAME` — Configured for `sricapital.srinikacreation.com`
- `group-qr.jpg` — Cropped QR code for **Indian Equity and Commodity Analysis Group**
- `README.md` — Deployment notes

## Step-by-Step Setup
1. Unzip `sri-capital-ready-kit.zip`.
2. Create a GitHub repository (e.g., `sri-capital`) and upload all files to the **root** folder.
3. Go to **Settings -> Pages -> Source**: select **Deploy from a branch**, `main`, `/ (root)`, then **Save**.
4. In **Cloudflare DNS** for `srinikacreation.com`, add:
   - Type: `CNAME`
   - Name: `sricapital`
   - Target: `<your-github-username>.github.io`
   - Proxy status: **DNS only** (grey cloud) until SSL is active.
5. In GitHub **Settings -> Pages -> Custom domain**, enter `sricapital.srinikacreation.com`, save, and enable **Enforce HTTPS**.
