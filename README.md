# Muzammil Ahmed — Portfolio

Static portfolio website for **www.muzammilahmed.com**. Plain HTML, CSS and JavaScript, so there's no build step.

## Deploy: GitHub → Vercel

1. **Create the repo.** On GitHub, click **New repository** and name it, for example, `muzammil-portfolio`. Don't add a README.
2. **Upload the files.** On the new repo page, click **uploading an existing file**. Drag in **everything inside this folder** (`index.html`, `404.html`, `vercel.json`, `assets/`, and the rest), then click **Commit changes**.
   `index.html` must be at the top level of the repo, not inside a sub-folder.
3. **Import into Vercel.** Go to [vercel.com/new](https://vercel.com/new), sign in with GitHub, and **Import** the repo. Use these settings:
   - Framework Preset: **Other**
   - Root Directory: `./`
   - Build Command: *leave empty*
   - Output Directory: *leave empty*

   Then click **Deploy**.
4. **Connect your domain.** In the Vercel project, open **Settings → Domains** and add `www.muzammilahmed.com` and `muzammilahmed.com`. Add the DNS records Vercel shows you at your domain provider. Vercel sets up HTTPS automatically.

Every time you change a file on GitHub, Vercel redeploys the site automatically.

## Structure

```
index.html            Website
404.html              "Page not found" page (Vercel uses it automatically)
vercel.json           Caching and security headers
robots.txt            For search engines
sitemap.xml           For search engines
site.webmanifest      "Add to home screen" details
assets/css/style.css  All styles (desktop and mobile)
assets/js/main.js     Animations and interactions
assets/js/vendor/     GSAP, ScrollTrigger and Lenis (smooth scroll)
assets/fonts/         Self-hosted fonts
assets/img/           Portrait, photos, work thumbnails, icons, share image
```

## Editing

- **Text:** edit `index.html`.
- **Work thumbnails:** replace `assets/img/work/work-1.webp` to `work-6.webp` (800×1000), plus the matching `-sm.webp` (480×600) and `.jpg` files. Keep the same file names.
- **Contact details:** they're in `index.html` and in `assets/js/main.js`. The form uses the WhatsApp number and email from `main.js`.
