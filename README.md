# STRIVO

A responsive, English-language footwear storefront for an IT STEP Academy frontend project. The homepage follows the supplied desktop and mobile artwork. The catalog, product detail, cart, brand and contact pages use the same visual system.

## Run locally

Open this folder in VS Code. Right-click `index.html` and select **Open with Live Server**. The compiled CSS is included. Alternatively run `python3 -m http.server 8000 --bind 127.0.0.1` in this folder and visit `http://127.0.0.1:8000/`. Use a local HTTP server so the browser can load external SVG symbols.

## Pages

| File | Purpose |
| --- | --- |
| index.html | Collection banner, category links, new arrivals, benefits and newsletter |
| products.html | Four shoes with category links that filter the list using CSS |
| product.html, court-bloom.html, tempo-knit.html, circuit-blue.html | Product gallery, available EU sizes, delivery information and related pairs |
| cart.html | Static single-item cart with a link to the collection |
| about.html | Brand concept, story, mission and values |
| contact.html | Contact details and validated demonstration form |

## Project files

- `img/` preserves the original product photographs and banners. Secondary gallery images load from `img/products/`.
- `assets/images/` contains compressed banner and category images and square catalog photos cropped from the original side views. Only surrounding whitespace was removed from the product images.
- `assets/icons/` contains the reconstructed brand mark, which also serves as the favicon, and a shared SVG sprite containing eight Lucide 1.8.0 icons. The Lucide license is in `assets/icons/lucide-LICENSE.txt`.
- `scss/` holds the style source. `css/main.css` is its compiled output.
- `prompts.txt` preserves the original brief. `PROJECT-EXPLANATION-GE.md` is the Georgian examination guide.

## Design and responsive layout

The palette uses orange (#ff4d00), near-black (#151515), gray (#555), warm off-white (#f4f3ef), and white. Helvetica Neue and Arial provide system-font fallbacks. The main headline prefers Arial Black. Product images use a shared aspect ratio and contain sizing. Category images use cover sizing with a lower focal point on narrow screens.

Flexbox arranges the navigation, cards, forms, cart, footer and interior pages. Wrapping rows use flex-basis to keep cards equally wide, including a partial last row. The container grows to 75rem. The catalog fits four cards per row above 1100px, three on tablets (641–1100px) and two on phones. Tablet home arrivals and benefits use two columns; at 48rem the menu switches to its compact presentation. At 40rem and below the homepage uses landscape category images, full-width card buttons and a separately positioned mobile hero. Focus styles and reduced-motion rules cover shared interactions.

## SCSS

All styles originate in `scss/main.scss` and its modules.

- **Variables** in `abstracts/_variables.scss` give names to colors, spacing, type, breakpoints, widths, radii, shadows, transitions and layering.
- **Mixins** in `abstracts/_mixins.scss` generate reusable groups of declarations. For example, `@include flex-columns(3)` creates three equal-width columns and `@include below($mobile)` wraps rules in a width query.
- **Partials** begin with an underscore. They organize related code and are compiled through the entry point. The abstract index uses **@forward** to expose tokens and mixins. Other modules use **@use** to load them.
- **Nesting** keeps short component-specific rules together. Inside `.category-list`, for example, the image rule targets just that section’s photos.
- `base/_global.scss` defines typography and element defaults. `layout/_shell.scss` styles the shared header, navigation and footer. `components/_cards.scss` contains reusable cards. The home and shop partials group landing-page and interior-page layouts.

Rebuild with the installed Dart Sass CLI:

```sh
sass --no-source-map scss/main.scss css/main.css
```

Watch while editing:

```sh
sass --watch scss/main.scss:css/main.css
```

## Editing the static site

The home page, catalog and related-product sections contain ordinary HTML cards. To change a price, edit its detail page and the cards that display it. Each detail page links to the original gallery photos. Category links such as `products.html#sport` select cards with CSS. The header search opens a native model picker. Select a name or type its first letters with the picker focused to narrow the list to that shoe. The mobile navigation uses the native HTML popover.

The newsletter and contact previews use built-in HTML validation. Valid submissions navigate to a confirmation fragment on the same page. The controls omit field names so entered values stay out of the request. The cart shows one pair of STRIVO Velocity X in EU 42 for 249 ₾. The site has no checkout, accounts or persistent customer data.
