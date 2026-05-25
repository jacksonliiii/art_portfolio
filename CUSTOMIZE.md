# pinekonei — Site Customization Guide

Everything you need to personalize the site and keep it updated.

---

## 🚀 Deploying to GitHub Pages (one-time setup)

The GitHub Actions workflow is already in place. You just need to enable GitHub Pages in your repo settings once:

1. Go to **github.com/jacksonliiii/art_portfolio**
2. Click **Settings** → **Pages** (left sidebar)
3. Under **Source**, select **GitHub Actions**
4. Click **Save**

That's it. Your site will be live at:

> **https://jacksonliiii.github.io/art_portfolio/**

Every time you push to `main`, the site redeploys automatically (takes ~60 seconds). You can watch progress under the **Actions** tab in your repo.

---

## 🌐 Custom Domain (optional)

If you want a custom domain like `pinekonei.com`:

1. Buy your domain from a registrar (Namecheap, Squarespace Domains, etc.)
2. In your registrar's DNS settings, add these records:

   | Type  | Name | Value                        |
   |-------|------|------------------------------|
   | A     | @    | 185.199.108.153               |
   | A     | @    | 185.199.109.153               |
   | A     | @    | 185.199.110.153               |
   | A     | @    | 185.199.111.153               |
   | CNAME | www  | jacksonliiii.github.io        |

3. In your repo: **Settings → Pages → Custom domain** → enter your domain
4. Tick **Enforce HTTPS** once it activates (may take up to 24 hours)
5. Create a file called `CNAME` in the root of this repo containing just your domain:
   ```
   pinekonei.com
   ```

---

## 🖼️ Adding Your Artwork

All placeholder colored boxes are waiting for real images. Drop your files in the `assets/` folder, then replace the placeholder div with an `<img>` tag.

**Recommended image sizes:**

| Location              | Ratio | Recommended size |
|-----------------------|-------|-----------------|
| Hero (home page)      | 4:3   | 1200 × 900 px   |
| Update card images    | 16:9  | 800 × 450 px    |
| Store product images  | 1:1   | 800 × 800 px    |
| About portrait        | 3:4   | 600 × 800 px    |

**How to swap a placeholder:**

Find this pattern in the HTML:
```html
<div class="img-placeholder" style="background: linear-gradient(...)">
  <svg>...</svg>
  <span>Your artwork here</span>
</div>
```

Replace it with:
```html
<img src="assets/your-image.jpg" alt="Description of this artwork">
```

The CSS will handle sizing automatically — just make sure your image is inside the parent wrapper div (e.g. `hero__image-wrap`, `update-card__image`, `product-card__image`).

**File format tips:** Use `.jpg` for photos/paintings, `.png` for anything with transparency, `.webp` for best file size. Keep images under 500 KB for fast loading.

---

## 🔗 Social Media Links

In **every HTML file**, find the social card or link blocks and replace `href="#"` with your real URLs:

```html
<!-- index.html and contact.html — update all of these -->
<a href="https://youtube.com/@YOUR_HANDLE"   class="social-card">
<a href="https://instagram.com/YOUR_HANDLE"  class="social-card">
<a href="https://x.com/YOUR_HANDLE"          class="social-card">
<a href="https://tiktok.com/@YOUR_HANDLE"    class="social-card">
<a href="https://discord.gg/YOUR_INVITE"     class="social-card">
```

Also update the `@pinekonei` handle text and `pinekonei server` labels to match your real handles.

---

## 📬 Contact Form (Formspree — free)

The contact form currently does nothing on submit. To make it send you emails:

1. Go to **formspree.io** and create a free account
2. Create a new form — copy your endpoint URL (looks like `https://formspree.io/f/abcdefgh`)
3. Open `contact.html` and find:
   ```html
   <form class="contact-form" action="#" method="POST">
   ```
   Replace `action="#"` with your Formspree URL:
   ```html
   <form class="contact-form" action="https://formspree.io/f/abcdefgh" method="POST">
   ```
4. Verify your email address in the Formspree dashboard

Submissions will go straight to your inbox. Free tier allows 50 submissions/month.

---

## 🎨 Commission Status Badge

The badge on the home page hero section shows your current commission availability.

Open `index.html` and find:
```html
<span class="commission-badge closed">Commissions Closed</span>
```

**To open commissions:**
```html
<span class="commission-badge open">Commissions Open</span>
```

**To close commissions:**
```html
<span class="commission-badge closed">Commissions Closed</span>
```

---

## 🛍️ Store Products

Each product card in `store.html` follows this pattern — edit the text and image for each item:

```html
<div class="product-card">
  <div class="product-card__image" style="background: ...">
    <!-- Replace the img-placeholder div with your image: -->
    <img src="assets/product-name.jpg" alt="Product name">
    <!-- Remove the badge line if not needed, or change text: -->
    <span class="product-card__badge">New</span>
    <!-- For sold out items, use: -->
    <span class="product-card__badge sold-out">Sold Out</span>
  </div>
  <div class="product-card__body">
    <p class="product-card__name">Product Name Here</p>
    <p class="product-card__type">Type · Details (e.g. "Print · A4 / A3")</p>
  </div>
  <div class="product-card__footer">
    <span class="product-card__price">$18.00</span>
    <!-- Link to your shop listing (Gumroad, Shopify, etc): -->
    <a href="https://your-shop-link.com" class="btn btn-primary" style="font-size:0.8rem; padding:0.4rem 1rem;">Buy</a>
  </div>
</div>
```

To **add a product**, copy one full `<div class="product-card">` block and paste it inside `.products-grid`.

To **remove a product**, delete the entire `<div class="product-card">...</div>` block.

---

## 📝 About Page

Open `about.html` and update:

- **Bio paragraphs** — find the `<div class="about__bio">` section and rewrite the `<p>` tags with your own story
- **Tools list** — find the `<div class="tags">` under "Tools & Software" and change the `<span class="tag">` items
- **What I make tags** — same pattern, under the "What I make" heading
- **Portrait image** — replace the `.img-placeholder` div with `<img src="assets/your-photo.jpg" alt="pinekonei">`

---

## ❓ FAQ

Open `faq.html`. Each question follows this pattern:

```html
<div class="faq-item">
  <button class="faq-question" aria-expanded="false">
    Your question here?
    <span class="faq-icon" aria-hidden="true"></span>
  </button>
  <div class="faq-answer" role="region">
    <div class="faq-answer__inner">
      <p>Your answer here. You can use <a href="#">links</a> too.</p>
    </div>
  </div>
</div>
```

To **add a question**, copy one `<div class="faq-item">` block and paste it before the closing `</div>` of `.faq-list`.

To **remove a question**, delete the entire `<div class="faq-item">...</div>` block.

---

## 🎨 Colors & Fonts

All colors and fonts are defined as CSS variables at the top of `css/style.css`. To change the accent color from sage green to something else, update just two lines:

```css
:root {
  --clr-accent:       #7A9E87;   /* ← main accent (change this) */
  --clr-accent-light: #A8C0B0;   /* ← lighter tint (change this) */
  --clr-accent-dark:  #5C7A69;   /* ← darker shade (change this) */
}
```

To change fonts, update the Google Fonts `<link>` in each HTML file's `<head>`, and change these two variables:

```css
:root {
  --font-heading: 'DM Sans', system-ui, sans-serif;
  --font-body:    'Inter', system-ui, sans-serif;
}
```

---

## 🔄 Pushing Updates

After making any changes, push them to GitHub and the site redeploys automatically:

```bash
git add .
git commit -m "update: describe your change"
git push
```

Watch the deploy: **github.com/jacksonliiii/art_portfolio → Actions tab**
