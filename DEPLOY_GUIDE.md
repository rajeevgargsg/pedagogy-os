# 🚀 Deploy PedagogyOS to GitHub + Streamlit Cloud

---

## FILES TO UPLOAD (you need exactly these 3)

```
app.py
requirements.txt
README.md
```

---

## STEP 1 — Create a GitHub Repository

1. Go to https://github.com/new
2. Fill in:
   - **Repository name:** `pedagogy-os`  (or any name you like)
   - **Visibility:** Public  ← required for free Streamlit Cloud
   - Leave everything else unchecked
3. Click **"Create repository"**

---

## STEP 2 — Upload Your Files

On the new empty repo page:

1. Click **"uploading an existing file"** (the link in the middle of the page)
2. Drag & drop all 3 files at once:
   - `app.py`
   - `requirements.txt`
   - `README.md`
3. Scroll down → click **"Commit changes"**

Your repo should now show 3 files. ✅

---

## STEP 3 — Deploy on Streamlit Community Cloud

1. Go to https://share.streamlit.io
2. Sign in with your GitHub account
3. Click **"New app"**
4. Fill in the form:

   | Field | Value |
   |-------|-------|
   | Repository | `your-username/pedagogy-os` |
   | Branch | `main` |
   | Main file path | `app.py` |

5. Click **"Deploy!"**

Streamlit will install dependencies and build — takes ~60 seconds.

---

## STEP 4 — Add Your API Key as a Secret

Your Anthropic API key must NOT be in the code. Add it as a secret:

1. On the Streamlit Cloud dashboard, click **⋮ (three dots)** next to your app
2. Select **"Settings"**
3. Go to the **"Secrets"** tab
4. Paste this (replace with your real key):

```toml
ANTHROPIC_API_KEY = "sk-ant-your-key-here"
```

5. Click **"Save"**

> The app already has a sidebar input for the API key, so this step is optional — 
> but using Secrets means you won't need to paste the key every session.

---

## STEP 5 — Open Your Live App

Your app URL will be:
```
https://your-username-pedagogy-os-app-xxxx.streamlit.app
```

Streamlit shows the exact URL after deployment. Share it with anyone!

---

## TROUBLESHOOTING

| Problem | Fix |
|---------|-----|
| "Module not found" error | Check `requirements.txt` is in the root of the repo |
| App crashes on start | Check the Streamlit Cloud logs (click "Manage app" → "Logs") |
| API errors | Make sure your key is valid at console.anthropic.com |
| Blank page | Hard-refresh the browser (Ctrl+Shift+R) |

---

## QUICK COMMAND LINE ALTERNATIVE (if you prefer Git)

```bash
git init
git add app.py requirements.txt README.md
git commit -m "Initial commit: PedagogyOS curriculum engine"
git remote add origin https://github.com/YOUR_USERNAME/pedagogy-os.git
git branch -M main
git push -u origin main
```

Then follow Steps 3–5 above.
