# Wikipedia Notability Checker — Vercel Deployment

## Deploy in 3 steps

### 1. Push to GitHub

Create a new GitHub repo and push this folder:

```bash
cd notability-vercel
git init
git add .
git commit -m "init"
git remote add origin https://github.com/YOUR_USERNAME/notability-checker.git
git push -u origin main
```

### 2. Import to Vercel

1. Go to https://vercel.com and sign in (or sign up free)
2. Click "Add New Project"
3. Import your GitHub repo
4. Under "Environment Variables", add:
   - Key: `ANTHROPIC_API_KEY`
   - Value: your `sk-ant-...` key
5. Click Deploy

### 3. Done

Vercel gives you a URL like `https://notability-checker.vercel.app`. That's your live site.

## File structure

```
notability-vercel/
  api/
    messages.js      ← serverless function (proxies Anthropic API)
  public/
    index.html       ← the app
  vercel.json        ← routing config
  package.json
```

## Custom domain (optional)

In your Vercel project settings → Domains → add your own domain.
