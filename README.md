# 🤖 AI Resume Analyzer — Free for Everyone

Powered by Groq AI. Your API key stays hidden on the server.
Visitors just upload and analyze — no setup, no signup needed.

---

## 🚀 Deploy to Vercel (5 minutes)

### Step 1 — Get free Groq API Key
1. Go to https://console.groq.com
2. Sign up free (just email)
3. Click **API Keys** → **Create API Key**
4. Copy your key (starts with `gsk_...`)

### Step 2 — Push to GitHub
```bash
git init
git add .
git commit -m "AI Resume Analyzer"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/ai-resume-analyzer.git
git push -u origin main
```

### Step 3 — Deploy on Vercel
1. Go to https://vercel.com → Login with GitHub
2. Click **Add New Project** → Import your repo
3. Click **Deploy**

### Step 4 — Add your API Key (the important step!)
1. In Vercel → go to your project → **Settings** → **Environment Variables**
2. Add a new variable:
   - **Name:** `GROQ_API_KEY`
   - **Value:** `gsk_your_actual_key_here`
3. Click **Save**
4. Go to **Deployments** → click **Redeploy** (⚠️ required after adding env vars)

Done! Your site is live and works for everyone. 🎉

---

## 📁 Project Structure
```
ai-resume-analyzer/
├── index.html          ← Frontend
├── api/
│   └── analyze.js      ← Serverless function (key lives here, hidden)
├── vercel.json         ← Vercel config
└── README.md
```

## 🔐 How the key stays safe
- Your key is stored in **Vercel Environment Variables** (encrypted)
- The frontend calls `/api/analyze` (your own server)
- Your server calls Groq with the key
- Users **never** see the key — not in HTML, not in JS, not in network tab

## 💰 Cost
- Vercel hosting: **Free**
- Groq API: **Free** (100 req/day on free tier, $0.05/1M tokens after)
