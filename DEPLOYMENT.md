# Deployment Guide - Somatic Sanctuary

This guide covers all available deployment options for the Somatic Sanctuary application.

## Option 1: GitHub Pages (Recommended for this repo)

GitHub Pages provides free hosting directly from your repository.

### Setup Steps:

1. **Enable GitHub Pages:**
   - Go to repository Settings → Pages
   - Select `Deploy from a branch`
   - Choose branch: `gh-pages`
   - Save

2. **Deploy:**
   ```bash
   npm run deploy
   ```

3. **Your site will be live at:**
   ```
   https://devamokshalotus-create.github.io/centarDEVA/
   ```

4. **With custom domain:**
   - Add a file named `CNAME` to the `public/` folder:
     ```
     somatic-sanctuary.dev
     ```
   - Update DNS records with your domain provider
   - Your site will be at: `https://somatic-sanctuary.dev`

---

## Option 2: Vercel (Best for performance)

Vercel is optimized for React and Vite applications.

### Setup Steps:

1. **Connect repository:**
   - Go to [Vercel.com](https://vercel.com)
   - Click "Add New" → "Project"
   - Import your GitHub repository

2. **Configure:**
   - Framework: Vite
   - Build Command: `npm run build`
   - Output Directory: `dist`

3. **Deploy:**
   - Click "Deploy"
   - Vercel will automatically deploy on every push to `main`

4. **Your site will be live at:**
   ```
   https://centar-deva.vercel.app (auto-generated)
   ```

5. **Custom domain:**
   - Add your domain in Vercel dashboard
   - Update DNS records

---

## Option 3: Netlify

Similar to Vercel with excellent React support.

### Setup Steps:

1. **Connect repository:**
   - Go to [Netlify.com](https://netlify.com)
   - Click "Add new site" → "Import an existing project"
   - Select GitHub and your repository

2. **Configure:**
   - Build Command: `npm run build`
   - Publish Directory: `dist`

3. **Deploy:**
   - Click "Deploy site"
   - Automatic deployments on push

4. **Your site will be live at:**
   ```
   https://centar-deva.netlify.app (auto-generated)
   ```

---

## Option 4: Base44 (Current host)

Your application is already configured for Base44.

### Details:
- **Current URL:** https://somatic-space-flow.base44.app
- **Analytics:** Built-in via Base44 badge
- **Features:** App logs, user tracking, app management

### Redeploy:
```bash
# Update your Base44 application with new builds
npm run build
# Upload dist/ folder to Base44 dashboard
```

---

## Option 5: Docker + Self-hosted

For complete control and custom infrastructure.

### Create Dockerfile:
```dockerfile
FROM node:18-alpine as builder
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

FROM nginx:alpine
COPY --from=builder /app/dist /usr/share/nginx/html
COPY nginx.conf /etc/nginx/conf.d/default.conf
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
```

### Build and run:
```bash
docker build -t somatic-sanctuary .
docker run -p 80:80 somatic-sanctuary
```

---

## Comparison Table

| Platform | Cost | Setup Time | Performance | Custom Domain |
|----------|------|-----------|-------------|---------------|
| **GitHub Pages** | Free | 5 min | Good | Yes |
| **Vercel** | Free tier | 3 min | Excellent | Yes |
| **Netlify** | Free tier | 3 min | Excellent | Yes |
| **Base44** | Varies | Pre-configured | Good | Yes |
| **Docker** | Your cost | 15 min | Excellent | Yes |

---

## Environment Variables

If you need environment variables for API endpoints, create a `.env` file:

```
VITE_API_URL=https://api.example.com
VITE_APP_ID=6a3fd05bb068024f94bd47b5
```

Access in your code:
```javascript
const apiUrl = import.meta.env.VITE_API_URL;
```

---

## Post-Deployment Checklist

- [ ] Test all pages load correctly
- [ ] Verify authentication flows work
- [ ] Check responsive design on mobile
- [ ] Validate SEO meta tags
- [ ] Test analytics tracking
- [ ] Verify PWA installation
- [ ] Check custom domain SSL certificate
- [ ] Monitor performance metrics
- [ ] Set up error tracking (Sentry)

---

## Continuous Integration

The repository includes a GitHub Actions workflow (`.github/workflows/deploy.yml`) that:
- Runs on every push to `main`
- Installs dependencies
- Builds the project
- Automatically deploys to GitHub Pages

Monitor workflow runs in: **Actions** tab of your repository

---

## Need Help?

- **GitHub Pages Docs:** https://docs.github.com/en/pages
- **Vercel Docs:** https://vercel.com/docs
- **Netlify Docs:** https://docs.netlify.com
- **Vite Docs:** https://vitejs.dev/guide/

---

**Recommended:** Start with **GitHub Pages** or **Vercel** for simplicity and performance.