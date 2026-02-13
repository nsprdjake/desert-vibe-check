# 🚀 Deployment Instructions

## ✅ Done
- [x] Game built (`index.html`)
- [x] Git repo initialized
- [x] Git author configured (jake@nsprd.com)
- [x] Initial commits made

## 📋 Next Steps (Manual)

### 1. Create GitHub Repo
Visit: https://github.com/new

Settings:
- **Owner:** nsprdjake
- **Repository name:** game-night
- **Visibility:** Public
- **Do NOT** initialize with README (we already have files)

Click "Create repository"

### 2. Push Code to GitHub
```bash
cd /Users/jack/.openclaw/workspace/game-night
git remote add origin git@github.com:nsprdjake/game-night.git
# OR if using HTTPS:
# git remote set-url origin https://github.com/nsprdjake/game-night.git
git push -u origin main
```

### 3. Deploy to Vercel
Visit: https://vercel.com/new

- Click "Import Project"
- Select "Import Git Repository"
- Enter: `https://github.com/nsprdjake/game-night`
- Click "Import"
- Leave all settings default
- Click "Deploy"

Vercel will auto-detect the static site and deploy in ~30 seconds.

### 4. Configure Custom Domain
In Vercel project settings:

1. Go to **Settings** → **Domains**
2. Add domain: `game.nsprd.com`
3. Vercel will show DNS instructions

### 5. Update DNS (Cloudflare/your DNS provider)
Add CNAME record:
```
Type:  CNAME
Name:  game
Value: cname.vercel-dns.com
TTL:   Auto
```

**Note:** Vercel may give you a specific subdomain like `cname-xyz.vercel-dns.com` - use that exact value.

### 6. Wait for DNS Propagation
Usually 5-60 minutes. Check status at: https://vercel.com/[project]/settings/domains

---

## 🎮 Game Features Delivered
✅ Single-page app (one HTML file)  
✅ Beautiful dark theme with gradients  
✅ Glass morphism cards  
✅ Smooth animations  
✅ Mobile-first responsive  
✅ 8 personality questions  
✅ 6 unique Palm Springs neighborhood results  
✅ Share button (copies to clipboard)  
✅ LocalStorage for returning users  
✅ Fun, gay-coded, cheeky copy  
✅ Emoji-heavy design  

## 🌈 Live Preview
Open locally:
```bash
cd /Users/jack/.openclaw/workspace/game-night
python3 -m http.server 8000
# Visit: http://localhost:8000
```

---

Built with ✨ in under 10 minutes
