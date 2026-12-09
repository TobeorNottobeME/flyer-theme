# FLYER: design & authoring contract

Free Shopify OS 2.0 theme by KIOSK (kioskthemes.com). Art direction: **clean minimal** (white, airy, sober, mass-appeal). Demo brand: RUE STUDIO.

## Color schemes (Dawn-style): READ FIRST

Colors are **not** global any more. `settings.color_schemes` is a `color_scheme_group`; each scheme is emitted as a `.color-<id>` class that re-points the same token names below. The first scheme also lands on `:root` as the page default.

**Every content section needs a `color_scheme` setting**. Put its class on the outer element of the section:

```liquid
<section class="fl-thing color-{{ section.settings.color_scheme }}" ...>
```

```json
{ "type": "color_scheme", "id": "color_scheme", "label": "t:labels.color_scheme", "default": "scheme-1" }
```

Inside the section, keep using `var(--color-bg)`, `var(--color-ink)`, `var(--color-accent)` and the rest. They resolve to whichever scheme is active. Never hardcode a color, and never read `settings.color_*` (those flat settings no longer exist).

`--color-ink-rgb` / `--color-bg-rgb` / `--color-shadow-rgb` are comma-separated triples for use in `rgba(var(--color-ink-rgb), 0.5)`.

## Tokens (defined in `snippets/css-variables.liquid`, editable in theme settings)

| Var | Default | Role |
| --- | --- | --- |
| `--color-bg` | `#FFFFFF` | page background |
| `--color-surface` | `#F6F6F5` | cards, inputs, secondary bg |
| `--color-ink` | `#1A1A1A` | text |
| `--color-muted` | `#666666` | secondary text (AA on white) |
| `--color-line` | `#E8E8E8` | borders, rules |
| `--color-accent` | `#1A1A1A` | buttons, highlights |
| `--color-on-accent` | `#FFFFFF` | text on accent |
| `--font-body-family` / `--font-heading-family` | Work Sans | via font_picker |
| `--font-size-base` | 16px | body size |
| `--heading-scale` | 1.25 | type scale ratio |
| `--page-width` | 1280px | max content width |
| `--page-margin` | 24px | min side margin |
| `--section-spacing` | 64px | default vertical rhythm |
| `--radius-btn` / `--radius-input` / `--radius-card` | 4 / 4 / 8px | corners |
| `--card-ratio` | 4 / 5 | product card image ratio |

Each surface family also has shape and shadow tokens. Use them, **never hardcoded values**:

| Family | Tokens |
| --- | --- |
| Buttons | `--radius-btn`, `--btn-border-width`, `--btn-border-opacity`, `--btn-shadow` |
| Inputs | `--radius-input`, `--input-border-*`, `--input-shadow` |
| Variant pills | `--pill-*` |
| Product cards | `--radius-card`, `--card-border-*`, `--card-shadow`, `--card-text-align`, `--card-image-padding` |
| Collection cards | `--coll-card-*` |
| Blog cards | `--blog-card-*` |
| Content containers | `--box-*` |
| Media | `--media-*` |
| Pop-ups | `--popup-*` |
| Drawers | `--drawer-*` |
| Badges | `--badge-radius` |
| Grid gaps | `--grid-gap-x/y` |
| Headings | `--heading-case` |

Ready-made classes in `critical.css` apply those families: `.fl-media`, `.fl-box`, `.fl-popup`, `.fl-drawer`, `.fl-reveal` (scroll reveal).

**Look**: lots of white space and hairline rules. Transitions are short (0.15–0.4s) and use ease. Images sit on `--color-surface`. Use tokens for every color and size. Use no `!important` beyond the few already in critical.css, and no ID selectors.

## Shared CSS already in `assets/critical.css`: REUSE, don't redefine

| Group | Classes |
| --- | --- |
| Buttons and forms | `.fl-btn`, `.fl-btn--secondary`, `.fl-input`, `.fl-select`, `.fl-textarea`, `.fl-label`, `.fl-field`, `.fl-form-status`, `.fl-form-status--error` |
| Headings and badges | `.fl-eyebrow`, `.fl-section-head`, `.fl-section-head--center`, `.fl-badge`, `.fl-badge--soldout` |
| Products | `.fl-card` (product card), `.fl-price`, `.fl-product-grid` (columns via `--grid-cols`, `--grid-cols-tablet`, `--grid-cols-mobile`) |
| Layout and utilities | `.shopify-section` grid (constrained by default, a `.full-width` child spans the viewport), `.fl-overlay` (scrim), `.visually-hidden`, `.skip-link` |

## Shared snippets: REUSE

- `{% render 'product-card', product: product %}`: every product listing. Optional: `show_quick_add`, `sizes`.
- `{% render 'price', product: product %}`: never render prices by hand.
- `{% render 'quick-add', product: product %}`: posts `/cart/add`, works without JS.
- `{% render 'image', image: ..., url: ..., width: ... %}`: generic responsive image.
- `{% render 'wishlist-button', product: product, class: '...' %}`: heart toggle; only renders when `settings.wishlist_enabled`. JS in `assets/wishlist.js`, storage key `fl:wishlist`.
- `{% render 'localization-form', kind: 'country'|'language', id_prefix: 'Header', class_prefix: 'fl-header__loc' %}`: Markets selector, native form (`<fl-localization>` defined in footer.liquid auto-submits).
- Quick view: put `data-quick-view-open data-handle="{{ product.handle }}"` on any button. The `{% javascript %}` of `snippets/quick-view-dialog.liquid` fetches `/products/<handle>?section_id=quick-view`. The result goes into the `<dialog data-quick-view>` that the same snippet renders once.

## Motion (bibliothèque d'animations de KIOSK)

Card hover = **S6 feuilletage** (second image shown flat, no fade). Buttons = **R1 pression d'encre** (`translateY(1px)` on `:active`). Links keep the hairline underline. Forbidden: `scale()` zoom on hover, fades in cascade, blur, bounce, pulse, parallax.

## Section authoring rules

1. **Autonomous sections**: each `.liquid` section carries its own `{% schema %}`, `{% stylesheet %}` and, if needed, `{% javascript %}`. Put `{% stylesheet %}` at root level, NEVER nested in if/for: Shopify rejects it. One of each max per file. `{% stylesheet %}` does NOT interpret Liquid. Dynamic values go inline: `style="--x: {{ section.settings.x }}"`.
2. **CSS prefix `fl-`**, BEM (`fl-hero__title`, `fl-hero--full`). Grid/flex items containing images get `min-width: 0`.
3. **Section vertical padding** (content sections only): two range settings, `padding_top` / `padding_bottom`. Each has min 0, max 120, step 4, unit px, default 48. Apply them on the section wrapper with `style="padding-block: {{ section.settings.padding_top }}px {{ section.settings.padding_bottom }}px"`.
4. **Schema**:
   - Labels are `t:` keys. Their text lives in `locales/en.default.schema.json` and `locales/fr.schema.json`.
   - `name`, preset names and block names: **25 characters or fewer**.
   - Ranges: min, max, step and default have **one decimal at most**. For a finer step, use whole hundredths and `divided_by: 100.0` in Liquid.
   - Content sections need a `"presets"` entry. Main template sections (product, collection, cart, search, 404, customers, password) have NO presets.
5. **Never** `"default": ""` (an empty string) on a setting. Shopify rejects the file without an error. Leave the key out.
6. **Storefront text**:
   - It comes from `{{ 'key' | t }}`, with the keys in `locales/en.default.json` and `locales/fr.json`. Read them first.
   - Add a missing key to both files, and report it.
   - Text the merchant edits is a schema setting with an English default.
   - In a Liquid string in single quotes, write an apostrophe as ’ (U+2019), never '.
7. **Liquid limits**:
   - No parentheses and no ternaries in conditions.
   - `contains` works on strings only.
   - A `for` loop stops at 50 items: use `{% paginate %}` for more.
   - Use `{% render %}` only, never `include`.
   - Snippets get all their data from parameters and start with `{% doc %}`.
8. **JS**:
   - Native code only, with no dependencies.
   - Custom elements are named `<fl-*>` and defined in `{% javascript %}`.
   - Guard `customElements.define` with `if (!customElements.get(...))`.
   - Code must run again safely in the theme editor (`shopify:section:load`).
   - Respect `prefers-reduced-motion`.
9. **A11y**: visible focus (`:focus-visible` inherited), 44px min targets. ARIA on drawers/dialogs (`aria-expanded`, `aria-controls`, focus trap + ESC on modals). `aria-live="polite"` on dynamic updates (cart count, form status). Alt text from Liquid objects. One `<h1>` per page (main sections only). Buttons vs links used correctly.
10. **Images**: `image_url` + `image_tag` with `widths` and `sizes`, `loading: 'lazy'` below the fold. Placeholders via `placeholder_svg_tag` when empty so sections preview nicely in the editor.

## JS contract (cart)

- Add-to-cart forms carry `data-quick-add` (cards) or `data-product-form` (product page).
- The cart drawer is `sections/cart-drawer.liquid`. `theme.liquid` renders it when `settings.cart_type == 'drawer'`. When one of those forms is sent, the drawer:
  1. Posts it to `routes.cart_add_url` with `Accept: application/javascript`.
  2. Renders itself again through the Section Rendering API (`?sections=cart-drawer`), then opens.
  3. Sends the `document` event **`fl:cart:change`** with `detail: { itemCount, failed }`.
- The header shows the count in `[data-cart-count]` and listens for `fl:cart:change`. An element with `data-cart-open` opens the drawer. Without JS, it stays a plain link to `routes.cart_url`. Everything must work without JS.
- When `settings.cart_type == 'page'`, no drawer is rendered; forms submit natively.

## Validation (mandatory before reporting done)

```bash
shopify theme check
```

It must report zero offenses. Theme Check misses some faults: a nested `{% stylesheet %}`, a schema name over 25 characters, an empty default. Follow the rules above anyway.

## Editorial layer (1.6): what makes FLYER feel designed

- **Section numbering**: the theme setting Layout > *Number section headings* adds the class `fl-numbered` to the `<body>` tag. Then `critical.css` runs one CSS counter over the `main` element. It prints `01`, `02` and so on before each `.fl-section-head` and `.fl-featured__head` heading. When a section head has a `.fl-eyebrow`, the number goes inside it. A new section gets its number by using the `.fl-section-head` class, so never write numbers by hand in an eyebrow.
- **Signature animations**: one recipe per role, never the same twice (see the *bibliothèque d'animations* skill). Zoom on hover is banned. Reveal on scroll exists for Dawn parity but ships **off**. The recipes:
  - E4 *ligne à ligne* on the Hero split title (the theme's signature).
  - E5 *tampon* on section numbers.
  - S6 *feuilletage* on product cards (second image, no fade).
  - S3 *plaque* on lookbook images.
  - R1 *pression d'encre* on solid buttons.
- **Hero split** (`sections/hero-split.liquid`): image 3fr, text 2fr, no section padding. The title comes from a textarea, and each line is masked on its own.
- **Lookbook** (`sections/lookbook.liquid`): varied ratios, an offset rhythm, and product links with their price.
- **Featured collection** has a `layout: editorial` option (first card spans 2×2 on desktop).
- **No theme credit**: 1.11.0 removed the footer's `show_kiosk_credit` setting and its link to the theme's developer. Do not add a credit back.
- Type: heading scale default 135 %, headings `letter-spacing: -0.02em`, `line-height: 1.15`.

## Languages: storefront and editor in English and French

- **Storefront**: `locales/en.default.json` and `locales/fr.json` keep the same keys. Every visible string goes through `| t`: no hardcoded copy in `.liquid` markup.
- **Theme editor**: since 1.9.0, section names, setting labels, options and help texts are `t:` keys. Their text lives in `locales/en.default.schema.json` and `locales/fr.schema.json`, with the same keys. A new setting gets its text in both files in the same commit.
- **Default content** (schema `default` values and presets) does not go through the locales. It is written in English, and the merchant translates it in the editor.
