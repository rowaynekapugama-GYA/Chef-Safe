# ChefSage — Marketing Website

Static marketing site for the ChefSage AI kitchen companion app.

## Deploy

### GitHub Pages
1. Push this repo to GitHub
2. Go to Settings → Pages → Source: `main` branch, `/ (root)` folder
3. Save — site live at `https://yourusername.github.io/chefsage-site`

### Netlify (recommended — instant)
1. Drag the entire folder into [netlify.com/drop](https://app.netlify.com/drop)
2. Live in seconds. Custom domain in Settings → Domain management.

### Vercel
```bash
npx vercel --prod
```

## Notes
- Single file: `index.html` — no build step, no dependencies
- All fonts loaded from Google Fonts CDN
- All images either Unsplash CDN or local Shutterstock files (see below)
- Replace `/mnt/user-data/uploads/shutterstock_*.jpg` paths with your actual hosted image URLs before deploying

## Image paths to update
Search for `/mnt/user-data/uploads/` in `index.html` and replace with your CDN/hosting URLs:
- `shutterstock_2209373761.jpg` — couple cooking (hero bg, footer)
- `shutterstock_2478512265.jpg` — woman with pasta (hero card, gallery)
- `shutterstock_2699922625.jpg` — mum with kids (hero card, gallery)  
- `shutterstock_2736523323.jpg` — woman cooking at night (hero card, CTA, gallery)
