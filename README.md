# Instant Site

A clean, responsive, multi‑page website — ready to deploy today.

## What’s inside
- **Home, About, Services, Contact** pages
- Mobile nav, accessible markup, semantic HTML
- Contact form wired for Formspree (swap your endpoint)
- No external dependencies; just HTML/CSS/JS

## Quick start
1. **Edit text**: open the `.html` files and replace copy with your own.
2. **Add your logo/images**: drop them into `assets/img/` and update `<img>` tags.
3. **Contact form**: create a Formspree project and replace the `action` URL in `contact.html`.
4. **Deploy** (choose one):
   - **Netlify**: drag the folder onto app.netlify.com → you’ll get a public URL instantly.
   - **Vercel**: import the folder as a new project → deploy.
   - **GitHub Pages**: push to a repo → Settings → Pages → select branch `/root`.

## Customize colors
Open `assets/css/style.css` and tweak the CSS variables at the top:
```css
:root{
  --primary: #2F64FF;
  --accent:  #00C7B1;
  --dark:    #0F172A;
  --light:   #F8FAFC;
}
```

## SEO/Meta
Each page has a `<title>` and `<meta name="description">`. Update those for better search results.

## License
Do anything you want with it. No attribution required.
