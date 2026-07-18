# 🚀 Fix the deploy — step by step (your requirements.txt isn't loading)

Your app has failed 3 times on an import line (plotly, then yfinance). Every one
of those is the SAME root cause: **Streamlit Cloud is not installing your
`requirements.txt`.** It reads that file **only from the repository ROOT**, and
your app keeps living in a subfolder (`trading/`), so Cloud never finds it.

The app now BOOTS even without yfinance — if you still see the "yfinance is not
installed" message, it means requirements still isn't loading. Follow these steps
exactly.

---

## Step 1 — Look at your GitHub repo's main page
Go to `github.com/<you>/<repo>`. Look at the file list on that first page.

- Do you see **`requirements.txt`** in that top-level list?
  - **NO / it's inside `trading/`** → that's the whole problem. Go to Step 2.
  - **YES, it's at the top** → go to Step 4 (it's a caching or branch issue).

## Step 2 — Move requirements.txt to the ROOT
Your repo must look like this:

```
<repo>/                          ← ROOT (top level)
├── requirements.txt             ← put it HERE
└── trading/
    └── ichimoku_dashboard.py    ← your app stays here
```

Easiest way on github.com (no git needed):
1. Open your repo → click **Add file → Create new file**.
2. In the filename box, type exactly: `requirements.txt`
   (make sure there's NO `trading/` in front of it — it must be at the root).
3. Paste this as the content:
   ```
   streamlit
   pandas
   numpy
   yfinance
   ```
4. Scroll down → **Commit new file**.

## Step 3 — Set the Main file path correctly
On share.streamlit.io → your app → **Settings** (or when creating it):
- **Main file path** = `trading/ichimoku_dashboard.py`
  (include the `trading/` folder — that's where the app is).

## Step 4 — Force a clean rebuild
Cloud caches the environment. A plain redeploy can reuse the OLD one that has no
yfinance. Force a fresh install:
- **Manage app** (bottom-right of your app) → **⋮** (top-right of that panel) →
  **Reboot app**.
- If it STILL fails: on share.streamlit.io, **delete** the app, then create it
  again from scratch. A brand-new app always does a clean `pip install`.

## Step 5 — Confirm from the log
**Manage app → ** scroll the terminal to the top of the boot. You should see a
line installing yfinance, e.g. `Collecting yfinance` / `Successfully installed
yfinance-…`. If you do NOT see yfinance being collected, requirements STILL isn't
being read — double-check Steps 1–2 (it's not at the root, or it's on a different
branch than the one deployed).

---

## Branch gotcha
If you committed `requirements.txt` to a branch (e.g. `dev`) but the app deploys
`main`, Cloud won't see it. Make sure the file is on the SAME branch shown in your
app's settings.

## Still stuck? Send me the log
Open **Manage app**, copy the first ~30 lines of the boot log (the part right
after it clones your repo), and paste them to me. That log says explicitly whether
requirements was found and what got installed — I'll pinpoint it from there.
