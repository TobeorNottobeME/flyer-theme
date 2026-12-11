## 1.13.0

This FLYER update adds three languages, two theme styles, new product page
blocks and two theme settings for product cards.

### Added
- **Important: two new theme settings.** **Show more images** and
  **Show rating** are on by default. You can turn them off in
  Theme settings › Product cards.
- **Languages.** Italian, German and Spanish are new. They work in the store
  and in the theme editor.
- **Theme styles.** **Ink** has square corners and uppercase headings.
  **Sand** has rounded corners and warm colors.
- **Product page.** Breadcrumbs, with a link back to the results. New blocks
  for delivery and returns, a gift option and a Proposition 65 warning.
- **Product page.** Volume pricing for B2B, back-order dates and combined
  listings. Plans show their saving and their prepaid total.
- **Product images.** Swipe on touch screens. The zoom has Previous and Next
  buttons and pinch zoom.
- **Cart.** **Mark this order as a gift** in the cart and the cart drawer.
  The drawer has a **View cart** link.
- **Shop Pay Installments.** The banner shows in the cart, the cart drawer and
  the quick view.
- **Header.** On larger screens, search can show an open field or an icon.
- **Slideshow.** Each slide can have its own image for phones.
- **Filters.** You choose which filter groups start open. Long lists have a
  button that shows the other values.
- **Search.** A **Load more** button or page numbers.
- **Blog.** The author and the comment count.
- **Newsletter forms.** The store name, address and email under the form.
- **Comparison.** Each column can read its price from a product.

### Changed
- **Important: comparison prices.** A price typed in a column no longer shows.
  Choose a product for each column, then clear the typed price.
- **Show language selector.** The header setting is now on by default. It
  shows only when the store has more than one language.
- **Products per page.** The collection page shows 50 products by default.
- **Testimonials rating.** The default rating is 0, which hides the stars.
  Choose 1 to 5 to show them.
- **Default texts.** Several sections start with short instructions again. A
  text you typed yourself is kept.
- **Theme style name.** The first theme style is now called **Flyer**.
- **Text sizes.** They follow the visitor's browser text size.
- **Quick order list.** A product with more than one option shows one row per
  value of its first option, with its swatch. A link opens the product page
  for the other options.

### Removed
- **Important: the pickup refresh button.** The classes `fl-pickup__error`
  and `fl-pickup__retry` are gone. CSS you added for them no longer applies.
- **Theme files.** The `facets-toolbar.js` script, the `quick-view.js`
  script and the `quick-add.liquid` snippet are gone. Their code now ships
  with the snippets that use it.
- **CSS classes.** `fl-wishlist-btn__icon` is gone: the heart is drawn by the
  button. Since 1.11.0, `fl-order__lines` and `is-vue` are gone too. CSS you
  added for them no longer applies.

### Other fixes and improvements
- **Cart.** The cart changes the right line when two lines share a key.
- **Large products.** Products with more than 250 variants work everywhere.
- **Quick view.** The Add button follows the chosen variant.
- **Search.** **Clear all** keeps a search with quotes. Counts past 1,000
  results read 1,000+.
- **Screen readers.** Product grids are lists, and the video button says what
  it does.
- **Layout shift.** Pages move less while fonts and app blocks load.
- **Collage.** In the theme editor, each video block shows its description.
- **Footer.** The withdrawal link always shows. With no page set, it opens
  your contact page.
- **Touch targets.** Titles, small links and account links are larger targets.
