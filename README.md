# 🏀 Basketball Release Calendar (PWA)

A picture-first 12-month rolling basketball sneaker & gear release calendar covering **Nike (incl. Jordan Brand)**, **Li-Ning (incl. Way of Wade / BADFIVE)**, **NOCTA**, **Under Armour**, **有志者 UZIS**, **野草赢 WEEDSSWIN**, **准者 Rigorer**, and **左右力量 Left Power**.

- **Sneakers**: Nike/Jordan & Li-Ning/Wade/BADFIVE only
- **Gear**: Slipper, Socks, Tank, Shorts, Compression Shirt, Legging, and 短紧身裤 across all 8 brand groups
- **Personal Controls**: Per-category visual browsing, persistent **`♥ Favorites`** (kept even after release), and persistent **`✕ Hide`** (saved locally in each device's browser)

## 3-Step Publish to GitHub Pages

1. Create an empty **public** repository on GitHub (e.g. `basketball-release-calendar`).
2. Push this folder:
   ```bash
   git remote add origin https://github.com/<your-username>/basketball-release-calendar.git
   git push -u origin main
   ```
3. In your GitHub repo, go to **Settings → Pages → Build and deployment → Source** and choose **GitHub Actions** (or **Deploy from a branch → `main` / `/docs`**). Your live URL will appear at `https://<your-username>.github.io/basketball-release-calendar/`.

## Add to iPhone Home Screen (PWA)

1. Open your GitHub Pages URL in **Safari** on iPhone.
2. Tap the **Share** button (bottom center) → **Add to Home Screen**.
3. Tap **Add** — it launches full-screen offline like a native app and auto-updates whenever new monthly drops are pushed.
