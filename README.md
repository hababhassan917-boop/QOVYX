# QOVYX | SUBHAN BHATTI — Activation Server

QOVYX video editor ka activation server aur Admin Panel.
Pro plan: Rs 499/month, 1 code = 2 devices, validity 1 month.

- `server.py` — activation server + Admin Panel (Python, koi framework nahi)
- `requirements.txt` — sirf Neon Postgres ke liye `psycopg`
- `render.yaml` — Render free tier par deploy karne ke liye

Publisher / Developer: **Subhan Bhatti**

Secrets (DATABASE_URL, ADMIN_PASSWORD, TOKEN_PRIVATE_KEY) kabhi is
repository mein mat rakho — ye sirf Render dashboard ke environment
variables mein jate hain.
