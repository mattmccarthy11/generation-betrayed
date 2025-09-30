# Setup Guide for Generation Betrayed

Quick setup instructions for deploying your Generation Betrayed landing page.

---

## Local Viewing

1. **Open the page locally:**
   ```bash
   # Navigate to project directory
   cd /Users/m/Documents/GitHub/generation-betrayed

   # Open in default browser (macOS)
   open index.html

   # Or open in specific browser
   open -a "Google Chrome" index.html
   open -a "Safari" index.html
   open -a "Firefox" index.html
   ```

2. **No build process required** - it's a self-contained HTML file

---

## Adding the Chart Image

The landing page references `figure2.png` (the Direct Taxes and Entitlements chart).

**To add it:**

1. Save your chart image as `figure2.png`
2. Place it in the same directory as `index.html`
3. The page will automatically display it

**Supported formats:** PNG, JPG, JPEG, WebP

**Recommended dimensions:** 1200px wide (auto height)

---

## Deploy to GitHub Pages

### Step 1: Initialize Git Repository

```bash
cd /Users/m/Documents/GitHub/generation-betrayed
git init
git add .
git commit -m "Initial commit: Generation Betrayed landing page"
```

### Step 2: Create GitHub Repository

1. Go to https://github.com/new
2. Repository name: `generation-betrayed`
3. Description: "Data-driven analysis of generational wealth inequality"
4. Public repository
5. **Don't** initialize with README (we already have one)
6. Click "Create repository"

### Step 3: Push to GitHub

```bash
# Add remote (replace YOUR-USERNAME with your GitHub username)
git remote add origin https://github.com/YOUR-USERNAME/generation-betrayed.git

# Create main branch and push
git branch -M main
git push -u origin main
```

### Step 4: Enable GitHub Pages

1. Go to your repository on GitHub
2. Click **Settings** (top right)
3. Click **Pages** (left sidebar)
4. Under "Source":
   - Branch: `main`
   - Folder: `/ (root)`
5. Click **Save**

### Step 5: Access Your Live Site

After 1-3 minutes, your site will be live at:
```
https://YOUR-USERNAME.github.io/generation-betrayed/
```

---

## Deploy to Netlify (Alternative)

### Option 1: Drag & Drop

1. Go to https://app.netlify.com/drop
2. Drag your project folder onto the upload area
3. Site goes live instantly with a random URL
4. Optional: Change to custom domain in Site Settings

### Option 2: GitHub Integration

1. Go to https://app.netlify.com
2. Click "New site from Git"
3. Connect to GitHub
4. Select `generation-betrayed` repository
5. Build settings:
   - Build command: (leave empty)
   - Publish directory: `/`
6. Click "Deploy site"

**Benefits of Netlify:**
- Instant deploy on every git push
- Free SSL certificate
- Custom domain support
- Form handling (if you add contact forms)
- Better performance/CDN

---

## Deploy to Vercel (Alternative)

### Quick Deploy

1. Install Vercel CLI:
   ```bash
   npm install -g vercel
   ```

2. Deploy:
   ```bash
   cd /Users/m/Documents/GitHub/generation-betrayed
   vercel
   ```

3. Follow prompts:
   - Setup and deploy: Yes
   - Scope: (your account)
   - Link to existing project: No
   - Project name: generation-betrayed
   - Directory: `./`
   - Want to override: No

4. Site goes live instantly

### GitHub Integration

1. Go to https://vercel.com/new
2. Import your GitHub repository
3. Configure:
   - Framework: Other
   - Root Directory: `./`
   - Build Command: (leave empty)
   - Output Directory: (leave empty)
4. Click "Deploy"

---

## Custom Domain Setup

### GitHub Pages + Custom Domain

1. Buy domain from Namecheap, Google Domains, etc.
2. In your repo, create file: `CNAME`
   ```
   generationbetrayed.com
   ```
3. In your domain registrar's DNS settings:
   ```
   Type: A
   Name: @
   Value: 185.199.108.153

   Type: A
   Name: @
   Value: 185.199.109.153

   Type: A
   Name: @
   Value: 185.199.110.153

   Type: A
   Name: @
   Value: 185.199.111.153

   Type: CNAME
   Name: www
   Value: YOUR-USERNAME.github.io
   ```
4. Wait 24-48 hours for DNS propagation

### Netlify + Custom Domain

1. In Netlify dashboard: Domain Settings
2. Add custom domain
3. Follow Netlify's DNS instructions
4. SSL certificate auto-generated

### Vercel + Custom Domain

1. In Vercel dashboard: Settings → Domains
2. Add domain
3. Update DNS records as instructed
4. SSL certificate auto-generated

---

## SEO Optimization

### Add Meta Tags (Already Included)

The HTML already includes basic meta tags. To enhance:

1. Open `index.html`
2. Add to `<head>` section:

```html
<!-- Open Graph / Facebook -->
<meta property="og:type" content="website">
<meta property="og:url" content="https://yoursite.com/">
<meta property="og:title" content="Generation Betrayed | How Boomers Failed Us">
<meta property="og:description" content="Data-driven analysis showing how Baby Boomers systematically destroyed economic opportunity for younger generations.">
<meta property="og:image" content="https://yoursite.com/social-preview.png">

<!-- Twitter -->
<meta property="twitter:card" content="summary_large_image">
<meta property="twitter:url" content="https://yoursite.com/">
<meta property="twitter:title" content="Generation Betrayed | How Boomers Failed Us">
<meta property="twitter:description" content="94% loss in purchasing power. $83T wealth hoarded. American Dream dead. The data proves it.">
<meta property="twitter:image" content="https://yoursite.com/social-preview.png">
```

### Create Social Preview Image

1. Create 1200×630px image with key statistic
2. Save as `social-preview.png`
3. Add to repository
4. Update meta tag URLs above

---

## Analytics (Optional)

### Google Analytics

1. Create account: https://analytics.google.com
2. Get tracking ID (G-XXXXXXXXXX)
3. Add before `</head>` in `index.html`:

```html
<!-- Google tag (gtag.js) -->
<script async src="https://www.googletagmanager.com/gtag/js?id=G-XXXXXXXXXX"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', 'G-XXXXXXXXXX');
</script>
```

### Plausible (Privacy-Focused Alternative)

1. Create account: https://plausible.io
2. Add domain
3. Add before `</head>`:

```html
<script defer data-domain="yourdomain.com" src="https://plausible.io/js/script.js"></script>
```

---

## Performance Optimization

### Image Optimization

If you add the `figure2.png` chart:

```bash
# Install imagemagick (if not installed)
brew install imagemagick

# Optimize PNG
convert figure2.png -strip -interlace Plane -quality 85% figure2-optimized.png

# Or use online tools:
# - TinyPNG: https://tinypng.com
# - Squoosh: https://squoosh.app
```

### Performance Tips

1. **Already optimized:**
   - No external dependencies
   - Inline CSS and JavaScript
   - Minimal file size (~25KB HTML)

2. **Further optimization:**
   - Enable compression on server (Gzip/Brotli) - automatic on Netlify/Vercel
   - Use WebP format for images
   - Lazy load images if you add more

---

## Updating Content

### To modify statistics or content:

1. Open `index.html` in any text editor
2. Find the section you want to update
3. Edit the HTML content
4. Save file
5. If using GitHub:
   ```bash
   git add index.html
   git commit -m "Update: [describe changes]"
   git push
   ```
6. Changes go live automatically (GitHub Pages, Netlify, Vercel)

### Common updates:

- **Update statistics:** Search for the specific number in `index.html`
- **Add new facts:** Copy a `.fact-item` div and modify
- **Change colors:** Edit the CSS variables in `<style>` section
- **Update CTA button:** Find `.cta-button` text and modify

---

## Sharing

After deployment:

1. **Use SHARE.md** for social media templates
2. **Copy short URL:**
   - Use bit.ly, tinyurl.com for shorter links
   - Or set up custom domain redirect

3. **QR Code:**
   - Generate at https://qr-code-generator.com
   - Add your URL
   - Download and share QR code

---

## Troubleshooting

### Page not loading on GitHub Pages

- Wait 3-5 minutes after enabling Pages
- Check Settings → Pages shows green success message
- Verify URL: `https://username.github.io/generation-betrayed/`
- Clear browser cache

### Image not showing

- Verify `figure2.png` is in same directory as `index.html`
- Check filename spelling (case-sensitive on servers)
- Try absolute path: `/figure2.png`

### Custom domain not working

- Wait 24-48 hours for DNS propagation
- Check DNS settings with: https://dnschecker.org
- Verify CNAME file exists in repository

### Styles not loading

- This shouldn't happen (CSS is inline)
- Clear browser cache: Cmd+Shift+R (Mac) / Ctrl+Shift+R (Windows)

---

## Next Steps

1. ✅ View locally to verify everything looks correct
2. ✅ Add `figure2.png` chart image
3. ✅ Deploy to GitHub Pages / Netlify / Vercel
4. ✅ Set up custom domain (optional)
5. ✅ Add analytics (optional)
6. ✅ Share using templates in SHARE.md
7. ✅ Monitor traffic and engagement

---

## Support

Questions or issues?

1. Check this SETUP.md file first
2. Review README.md for project overview
3. Check DATA-SOURCES.md for statistics verification
4. Open an issue on GitHub

---

**The numbers don't lie. The system is broken. Now share the truth.**
