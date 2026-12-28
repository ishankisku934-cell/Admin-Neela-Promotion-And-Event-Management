# NEELA Admin Panel (GitHub Pages Repository)

Independent static frontend for **NEELA – Event Management & Offline Promotions** administration.

## Architecture
- Hosted on **GitHub Pages** (separate public repository from the Client Website).
- Connects over **HTTPS** to your local **Node.js + Express + MySQL** backend exposed via **Cloudflare Tunnel**.
- Protected by **JWT Bearer authentication** (`POST /api/auth/login`). No database credentials or passwords are stored in this repository.

## Quick Configuration
1. Edit `config.js` and set `API_BASE_URL` to your Cloudflare Tunnel HTTPS URL (e.g., `https://api.yourdomain.com`).
2. Ensure your GitHub Pages origin (e.g., `https://<username>.github.io`) is listed in `ALLOWED_ORIGINS` inside your Windows backend's `.env` file.
3. Push this folder to its own GitHub repository and enable **Settings → Pages → Deploy from branch (`main`, `/root`)**.
