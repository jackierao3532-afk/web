# Sakura Head Spa — Netlify + GitHub Starter Site

This is a static, Netlify-ready head spa website starter inspired by the public feature structure of a Japanese head spa business site. It does **not** copy any third-party images, logo files, proprietary code, exact layout, or full original copy.

## Included functionality

- Home page with hero section and calls to action
- Treatments page with category filters
- Treatment detail pages with packages, prices, features and steps
- Booking enquiry form using Netlify Forms
- Gift-card enquiry form using Netlify Forms
- Journeys / package page
- Product grid page
- Health eligibility page
- Our Story page
- Contact page with locations
- Location detail pages
- Blog page with client-side search
- FAQ accordion
- Privacy and terms placeholder pages
- Netlify SPA routing via `_redirects`

## How to edit content

Open `js/data.js` and edit:

- `business`
- `treatments`
- `journeys`
- `locations`
- `products`
- `blogs`
- `faqs`
- `eligibility`

Most website text, prices and cards are controlled from this one file.

## How to edit design

Open `css/styles.css`.

The main colors are at the top:

```css
:root {
  --ink: #26211f;
  --cream: #f8f1e8;
  --rose: #c78378;
  --sage: #75846d;
}
```

## How to publish on GitHub + Netlify

1. Create a new GitHub repository.
2. Upload all files in this folder.
3. Open Netlify.
4. Choose **Add new site → Import an existing project**.
5. Connect your GitHub repository.
6. Build command: leave empty.
7. Publish directory: `.`
8. Deploy.

## Local preview

You can open `index.html` directly, but SPA routing works better with a small local server:

```bash
python -m http.server 8888
```

Then open:

```text
http://localhost:8888
```

## Important legal note

Before using this for a real business, replace all demo content, prices, locations, legal pages and policies with your own information. Do not use third-party trademarks, logos, photos or copied website text unless you have permission.
