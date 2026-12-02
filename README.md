# DealNest website source

A responsive static website starter for the DealNest product-review and buying-guide brand.

## Files
- `index.html` — complete homepage preview.
- `assets/styles.css` — responsive navy-and-gold styling.
- `assets/script.js` — mobile navigation and current-year footer.
- `assets/favicon.svg` — simple DealNest favicon source.
- `content/` — editable About, Editorial Policy, Affiliate Disclosure, Privacy Policy, Disclaimer and Contact pages.
- `blogger/` — Blogger implementation notes and gadget markup.

## Preview locally
Open `index.html` in a modern browser. No build tools or dependencies are required.

## Blogger installation
This source package is a static preview plus Blogger-ready content/gadget markup. It is **not** a complete Blogger XML theme. Blogger themes require Blogger's XML template tags and widget structure; do not paste `index.html` into Theme > Edit HTML.

1. Create a Blogger blog and choose a built-in theme such as Contempo.
2. Back up the current theme.
3. Use the Blogger Layout editor to add the homepage gadget markup in `blogger/homepage-gadget.html` as an HTML/JavaScript gadget.
4. Add the CSS from `blogger/blogger-custom-css.css` under Theme > Customize > Advanced > Add CSS, if that control is available for your chosen theme.
5. Create Blogger Pages using the corresponding text in `content/`.
6. Replace all placeholder links, add your contact method, and test on mobile.

## Affiliate compliance reminders
- Do not add Amazon affiliate links until you are accepted into the applicable Associates program and have generated links using permitted tools.
- Display the Amazon-required statement prominently: `As an Amazon Associate I earn from qualifying purchases.`
- Add clear disclosures near affiliate links.
- Use Amazon product images, prices, ratings and other content only in ways permitted by the current Associates Program policies and licenses.
- Do not fabricate product tests, ratings, reviews, prices, stock or personal experience.
- The privacy and disclaimer pages are starter drafts. Update them to match the services and data practices actually used on your site.

## Before launch
- Check domain/subdomain availability.
- Add a real contact email or contact form.
- Add original articles and real product research.
- Verify all links and disclosures.
- Set Blogger title, description, language and search visibility.
- Connect Google Search Console and submit the Blogger sitemap.

### Blogger gadget and CSS
- `blogger/homepage-gadget.html` — paste into a Layout > Add a Gadget > HTML/JavaScript gadget.
- `blogger/blogger-custom-css.css` — starter CSS for Theme > Customize > Advanced > Add CSS.
