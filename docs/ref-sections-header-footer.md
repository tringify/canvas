---
title: Sections: header, footer and overlays
order: 65
---

The header group sits at the top of every page and the footer group at the bottom; overlays open over any page. Change them in the theme editor from any page.

## Age check

Visitors from certain countries see a yes or no age question as a card, full-screen photo or split screen, and it hides once they have confirmed.

Used on: Overlays (popups, drawers and banners on every page).

**Design**

| Setting | Type | Default | Details |
|---|---|---|---|
| Layout | Choice | Card over the page | Options: Card over the page, Photo filling the screen, Split: photo and panel, Minimal card |
| Page behind the check | Choice | Dimmed | Options: Dimmed, Blurred, Hidden. Shown when Layout is Card over the page or Minimal card |
| Colour scheme | Colour scheme | White |  |

**Image**

| Setting | Type | Default | Details |
|---|---|---|---|
| Image | Image |  | Shown when Layout is Photo filling the screen or Split: photo and panel |
| Focal point | Point on the photo |  | Shown when Image is filled in |

**Content**

| Setting | Type | Default | Details |
|---|---|---|---|
| Logo | Image |  |  |
| Logo width | Slider | 120px | 40–320px, steps of 4. Shown when Logo is filled in |
| Show store name | On/off | On | Shown when Logo is empty |
| Show minimum age | On/off | On |  |

Takes the shared theme blocks: Small text above heading, Heading, Text, Image, Spacer (see [Blocks](ref-blocks)).

## Announcement bar

A strip of short messages, each able to link elsewhere, that changes on a timer you set, with previous and next buttons when more than one is switched on.

Used on: Header group (top of every page).

**Design**

| Setting | Type | Default | Details |
|---|---|---|---|
| Change every | Slider | 5s | 3–10s, steps of 1 |
| Colour scheme | Colour scheme | Light grey |  |

**Blocks**

- **Message**:
  - Text (Text, default “Welcome to our store”)
  - Link (Link)

Up to 4 blocks.

## Cart drawer

A cart panel that opens over the page, titled with the item count once there are items, with a close button and the shopper's line items below.

Used on: Overlays (popups, drawers and banners on every page).

**Layout**

| Setting | Type | Default | Details |
|---|---|---|---|
| Opens from | Choice | Right | Options: Right, Left |
| Style | Choice | Floating card | Options: Floating card, Full height |
| Width | Slider | 440px | 360–560px, steps of 20 |

**Design**

| Setting | Type | Default | Details |
|---|---|---|---|
| Colour scheme | Colour scheme | White |  |

**Empty state**

| Setting | Type | Default | Details |
|---|---|---|---|
| Heading | Text | “Your cart is empty” |  |
| Text | Text |  |  |
| Button label | Text | “Continue shopping” |  |
| Link | Link |  |  |

**Blocks**

- **Line items**:
  - Cart line image (Choice, default Customer's design when there is one, Options: Customer's design when there is one, Product image)
  - Design image fit (Choice, default Show the whole design, Options: Show the whole design, Fill the frame. Shown when Cart line image is Customer's design when there is one)
  - Group customized items of the same product (On/off, default On)
  - Show item details (On/off, default On)
  - Show Clear cart (On/off, default On)
- **Free shipping progress**:
  - Show (On/off, default On)
- **Gifts and offers**:
  - Show (On/off, default On)
- **Discount codes**:
  - Show available discounts (On/off, default On)
- **Totals**:
  - Show (On/off, default On)
- **Price notes**:
  - Tax note (On/off, default On)
  - Duty note (On/off, default On)
- **Order limit notice**:
  - Below the minimum ({amount} is the amount still to add) (Text, default “Add {amount} more to check out.”)
  - Above the maximum ({amount} is the amount to remove) (Text, default “Your order is over the checkout limit. Remove {amount} to check out.”)
  - Tone (Choice, default Alert, Options: Subtle, Accent, Alert)
- **Optional services**:
  - Heading (Text, default “Optional services”)
  - Show description (On/off, default Off)
  - Style (Choice, default Plain, Options: Plain, Outline, Accent)
- **Checkout button**:
  - Show (On/off, default On)
- **Express checkout**:
  - Show (On/off, default On)
- **Note below the checkout button**:
  - Note below the checkout button (Formatted text)
- **Customer note**:
  - Heading (Text, default “Note for the store”)
- **Shipping estimate**:
  - Heading (Text, default “Estimate shipping”)

Up to 20 blocks. Takes the shared theme blocks: Cart recommendations (see [Blocks](ref-blocks)). Takes app blocks from installed apps.

## Cookie banner

Shown only to visitors whose consent the store requires and who have not yet chosen, as a bar, corner card, centred dialog or side panel.

Used on: Overlays (popups, drawers and banners on every page).

**Content**

| Setting | Type | Default | Details |
|---|---|---|---|
| Heading | Text | “We value your privacy” |  |
| Text | Text (several lines) | “We use cookies to run the store and, with your permission, to understand visits and show relevant ads.” |  |
| Cookie categories | Choice | Compact: behind “Choose cookies” | Options: Compact: behind “Choose cookies”, Detailed: every category with what it is for |

**Design**

| Setting | Type | Default | Details |
|---|---|---|---|
| Layout | Choice | Card in a corner | Options: Card in a corner, Bar along the bottom, Centred dialog, Side panel |
| Position | Choice | Start | Options: Start, Centre, End. Corner card: left, centre or right. For a full-width strip, choose the bottom bar layout. Shown when Layout is Card in a corner or Side panel |
| Colour scheme | Colour scheme | White |  |

## Country prompt

Shown only when the store decides, it offers the suggested country in one click and a picker for others, as a bar, card, dialog or sheet.

Used on: Overlays (popups, drawers and banners on every page).

**Design**

| Setting | Type | Default | Details |
|---|---|---|---|
| Layout | Choice | Centred dialog | Options: Centred dialog, Sheet from the bottom, Bar along the top, Card in a corner |
| Position | Choice | End | Options: Start, End. Shown when Layout is Card in a corner |
| Colour scheme | Colour scheme | White |  |

**Content**

| Setting | Type | Default | Details |
|---|---|---|---|
| Picker for other countries | Choice | Button that opens a list with search | Options: Theme setting, Dropdown, Compact pill (flag and currency), Flags with names in a dialog, Button that opens a list with search, Text links |

## Footer

A grid of footer columns holding menus, text, newsletter signup, social links, contact details or payment methods, then a bottom bar; an empty column leaves no gap.

Used on: Footer group (bottom of every page).

**Layout**

| Setting | Type | Default | Details |
|---|---|---|---|
| Columns on desktop | Slider | 4 | 1–6, steps of 1 |
| Columns on tablets | Slider | 2 | 1–4, steps of 1 |
| Columns on phones | Slider | 2 | 1–2, steps of 1 |
| Alignment | Choice | Start | Options: Start, Centre |
| Fold columns behind their headings on phones | On/off | Off |  |
| Space above | Slider | 100% | 0–300%, steps of 10. 100% is the theme’s spacing; 0% removes the space |
| Space below | Slider | 100% | 0–300%, steps of 10. 100% is the theme’s spacing; 0% removes the space |
| Bottom bar | Choice | Spread out | Options: Spread out, Start, Centre |
| Line above the bottom bar | On/off | On |  |

**Design**

| Setting | Type | Default | Details |
|---|---|---|---|
| Colour scheme | Colour scheme | Light grey |  |

**Blocks**

- **Copyright**:
  - Copyright text ({year} and {store} are filled in; blank shows the store name) (Text)
- **Policy links**:
  - Show policy links (On/off, default On)
  - Show cookie preferences link (On/off, default On)
  - Show “Your data” link (On/off, default On)
  - Show “Contact us” link (your store’s contact email) (On/off, default On)
- **Country and language**:
  - Show country and language pickers (On/off, default On)
  - Picker style (Choice, default Theme setting, Options: Theme setting, Dropdown, Compact pill (flag and currency), Flags with names in a dialog, Button that opens a list with search, Text links)
- **Social links**:
  - Show social media links (On/off, default On)
  - Style (Choice, default Icons, Options: Icons, Icons with names)
- **Payment methods**:
  - Payment methods you accept (comma-separated) (Text)
- **Note**:
  - Text (Formatted text)
- **Powered by Tringify**:
  - Show “Powered by Tringify” (On/off, default On)

Up to 16 blocks. Takes the shared theme blocks: Footer column, Newsletter form (see [Blocks](ref-blocks)).

## Footer: compact

One row with an optional store name, menus, text, social links or logo, and the bottom bar at the end, wrapping only when the line is full.

Not on a page yet: add it in the theme editor.

**Content**

| Setting | Type | Default | Details |
|---|---|---|---|
| Show store name | On/off | On |  |

**Design**

| Setting | Type | Default | Details |
|---|---|---|---|
| Show top border | On/off | On |  |
| Colour scheme | Colour scheme | Light grey |  |

**Layout**

| Setting | Type | Default | Details |
|---|---|---|---|
| Alignment | Choice | Start | Options: Start, Centre |
| Space above | Slider | 100% | 0–300%, steps of 10. 100% is the theme’s spacing; 0% removes the space |
| Space below | Slider | 100% | 0–300%, steps of 10. 100% is the theme’s spacing; 0% removes the space |

**Blocks**

- **Copyright**:
  - Copyright text ({year} and {store} are filled in; blank shows the store name) (Text)
- **Policy links**:
  - Show policy links (On/off, default On)
  - Show cookie preferences link (On/off, default On)
  - Show “Your data” link (On/off, default On)
  - Show “Contact us” link (your store’s contact email) (On/off, default On)
- **Country and language**:
  - Show country and language pickers (On/off, default On)
  - Picker style (Choice, default Theme setting, Options: Theme setting, Dropdown, Compact pill (flag and currency), Flags with names in a dialog, Button that opens a list with search, Text links)
- **Social links**:
  - Show social media links (On/off, default On)
  - Style (Choice, default Icons, Options: Icons, Icons with names)
- **Payment methods**:
  - Payment methods you accept (comma-separated) (Text)
- **Note**:
  - Text (Formatted text)
- **Powered by Tringify**:
  - Show “Powered by Tringify” (On/off, default On)

Up to 16 blocks. Takes the shared theme blocks: Menu links, Text, Social links, Logo (see [Blocks](ref-blocks)).

## Footer: wordmark

Footer columns and bottom bar with the store name, or an image, set as wide as the page above or below them.

Not on a page yet: add it in the theme editor.

**Wordmark**

| Setting | Type | Default | Details |
|---|---|---|---|
| Wordmark text (empty = store name) | Text |  |  |
| Wordmark image (replaces the text) | Image |  |  |
| Wordmark position | Choice | Bottom | Options: Top, Bottom |
| Wordmark style | Choice | Solid | Options: Solid, Outline, Soft tint |
| Let the wordmark run off the bottom edge | On/off | Off |  |

**Layout**

| Setting | Type | Default | Details |
|---|---|---|---|
| Columns on desktop | Slider | 4 | 1–6, steps of 1 |
| Columns on tablets | Slider | 2 | 1–4, steps of 1 |
| Columns on phones | Slider | 2 | 1–2, steps of 1 |
| Alignment | Choice | Start | Options: Start, Centre |
| Fold columns behind their headings on phones | On/off | On |  |
| Space above | Slider | 100% | 0–300%, steps of 10. 100% is the theme’s spacing; 0% removes the space |
| Space below | Slider | 100% | 0–300%, steps of 10. 100% is the theme’s spacing; 0% removes the space |
| Bottom bar | Choice | Spread out | Options: Spread out, Start, Centre |
| Line above the bottom bar | On/off | On |  |

**Design**

| Setting | Type | Default | Details |
|---|---|---|---|
| Colour scheme | Colour scheme | Black |  |

**Blocks**

- **Copyright**:
  - Copyright text ({year} and {store} are filled in; blank shows the store name) (Text)
- **Policy links**:
  - Show policy links (On/off, default On)
  - Show cookie preferences link (On/off, default On)
  - Show “Your data” link (On/off, default On)
  - Show “Contact us” link (your store’s contact email) (On/off, default On)
- **Country and language**:
  - Show country and language pickers (On/off, default On)
  - Picker style (Choice, default Theme setting, Options: Theme setting, Dropdown, Compact pill (flag and currency), Flags with names in a dialog, Button that opens a list with search, Text links)
- **Social links**:
  - Show social media links (On/off, default On)
  - Style (Choice, default Icons, Options: Icons, Icons with names)
- **Payment methods**:
  - Payment methods you accept (comma-separated) (Text)
- **Note**:
  - Text (Formatted text)
- **Powered by Tringify**:
  - Show “Powered by Tringify” (On/off, default On)

Up to 16 blocks. Takes the shared theme blocks: Footer column, Newsletter form (see [Blocks](ref-blocks)).

## Header

Logo and menu in the bar, with search, account, wishlist, cart, language and links on the right in the order set; it can stay in view when scrolling.

Used on: Header group (top of every page).

**Logo**

| Setting | Type | Default | Details |
|---|---|---|---|
| Layout | Choice | Logo left, menu beside it | Options: Logo left, menu beside it, Logo centred, menu on the left, Name centred, menu on a row below, Minimal: menu behind a button |

**Design**

| Setting | Type | Default | Details |
|---|---|---|---|
| Sticky header | Choice | Comes back when scrolling up | Options: Scrolls away with the page, Comes back when scrolling up, Always pinned to the top |
| Show bottom border | On/off | Off |  |
| Colour scheme | Colour scheme | White |  |

**Blocks**

- **Logo**:
  - Logo (Image)
  - Logo width (Slider, default 120px, 60–300px, steps of 5)
  - Logo maximum height (Slider, default 200px, 20–200px, steps of 5)
- **Menu**:
  - Menu (Menu)
- **Search**:
  - Show search (On/off, default On)
  - Search hint (Text, default “Search products”)
  - Search button word (Text, default “Search”)
- **Account**:
  - Show account icon (On/off, default On)
- **Wishlist**:
  - Show wishlist icon (On/off, default On)
  - Show on phones (On/off, default On, Shown when Show wishlist icon is On)
- **Cart**:
  - Show (On/off, default On)
- **Country and language**:
  - Show country picker (On/off, default On)
  - Show language picker (On/off, default On)
  - Picker style (Choice, default Compact pill (flag and currency), Options: Theme setting, Dropdown, Compact pill (flag and currency), Flags with names in a dialog, Button that opens a list with search, Text links)
- **Link**:
  - Link label (Text)
  - Link (Link)

Up to 12 blocks.

## Header: mega menu

A header with the logo, a wide search field and icons on one row, and a menu row whose items open full-width panels of links and promotions.

Not on a page yet: add it in the theme editor.

**Navigation**

| Setting | Type | Default | Details |
|---|---|---|---|
| Menu alignment | Choice | Left | Options: Left, Centre |

**Design**

| Setting | Type | Default | Details |
|---|---|---|---|
| Sticky header | Choice | Comes back when scrolling up | Options: Scrolls away with the page, Comes back when scrolling up, Always pinned to the top |
| Show bottom border | On/off | Off |  |
| Colour scheme | Colour scheme | White |  |

**Blocks**

- **Logo**:
  - Logo (Image)
  - Logo width (Slider, default 120px, 60–300px, steps of 5)
  - Logo maximum height (Slider, default 200px, 20–200px, steps of 5)
- **Menu**:
  - Menu (Menu)
- **Search**:
  - Show search (On/off, default On)
  - Search hint (Text, default “Search products”)
  - Search button word (Text, default “Search”)
- **Account**:
  - Show account icon (On/off, default On)
- **Wishlist**:
  - Show wishlist icon (On/off, default On)
  - Show on phones (On/off, default On, Shown when Show wishlist icon is On)
- **Cart**:
  - Show (On/off, default On)
- **Country and language**:
  - Show country picker (On/off, default On)
  - Show language picker (On/off, default On)
  - Picker style (Choice, default Compact pill (flag and currency), Options: Theme setting, Dropdown, Compact pill (flag and currency), Flags with names in a dialog, Button that opens a list with search, Text links)
- **Link**:
  - Link label (Text)
  - Link (Link)

Up to 16 blocks. Takes the shared theme blocks: Mega promo (see [Blocks](ref-blocks)).

## Header: split

Logo in the middle, menu items divided either side of it and icons on the right, optionally transparent over a full-width image at the top of the page.

Not on a page yet: add it in the theme editor.

**Navigation**

| Setting | Type | Default | Details |
|---|---|---|---|
| Menu items left of the logo (0 = half) | Slider | 0 | 0–8, steps of 1 |

**Design**

| Setting | Type | Default | Details |
|---|---|---|---|
| Sticky header | Choice | Comes back when scrolling up | Options: Scrolls away with the page, Comes back when scrolling up, Always pinned to the top |
| Show bottom border | On/off | Off |  |
| Colour scheme | Colour scheme | White |  |

**Transparent header**

| Setting | Type | Default | Details |
|---|---|---|---|
| Transparent over a full-width image at the top of the page | On/off | Off |  |
| Text and icons over the image | Choice | Light | Options: Light, Dark. Shown when Transparent over a full-width image at the top of the page is On |
| Logo over the image (optional) | Image |  | Shown when Transparent over a full-width image at the top of the page is On |
| Shade the top of the image | On/off | On | Shown when Transparent over a full-width image at the top of the page is On |

**Blocks**

- **Logo**:
  - Logo (Image)
  - Logo width (Slider, default 120px, 60–300px, steps of 5)
  - Logo maximum height (Slider, default 200px, 20–200px, steps of 5)
- **Menu**:
  - Menu (Menu)
- **Search**:
  - Show search (On/off, default On)
  - Search hint (Text, default “Search products”)
  - Search button word (Text, default “Search”)
- **Account**:
  - Show account icon (On/off, default On)
- **Wishlist**:
  - Show wishlist icon (On/off, default On)
  - Show on phones (On/off, default On, Shown when Show wishlist icon is On)
- **Cart**:
  - Show (On/off, default On)
- **Country and language**:
  - Show country picker (On/off, default On)
  - Show language picker (On/off, default On)
  - Picker style (Choice, default Compact pill (flag and currency), Options: Theme setting, Dropdown, Compact pill (flag and currency), Flags with names in a dialog, Button that opens a list with search, Text links)
- **Link**:
  - Link label (Text)
  - Link (Link)

Up to 12 blocks.

## Popup

A dialog, corner card, bottom sheet or side panel with content and an optional photo, opening after a delay, scroll or pointer leaving the page, on chosen pages.

Not on a page yet: add it in the theme editor.

**Image**

| Setting | Type | Default | Details |
|---|---|---|---|
| Image | Image |  |  |
| Image description (alt text) | Text |  | Shown when Image is filled in |
| Focal point | Point on the photo |  | Shown when Image is filled in |
| Photo | Choice | Beside the content | Options: Beside the content, Above the content. Shown when Image is filled in |

**Design**

| Setting | Type | Default | Details |
|---|---|---|---|
| Layout | Choice | Centred dialog | Options: Centred dialog, Card in a corner, Sheet from the bottom, Side panel |
| Position | Choice | End | Options: Start, End. Shown when Layout is Card in a corner or Side panel |
| Width | Slider | 480px | 300–720px, steps of 10 |
| Alignment | Choice | Start | Options: Start, Centre |
| Colour scheme | Colour scheme | White |  |

**When it shows**

| Setting | Type | Default | Details |
|---|---|---|---|
| Opens | Choice | After a delay | Options: After a delay, After the shopper scrolls, When the pointer leaves the page (phones: after the delay) |
| Delay | Slider | 5s | 0–60s, steps of 1. Shown when Opens is After a delay or When the pointer leaves the page (phones: after the delay) |
| Scrolled down | Slider | 40% | 10–90%, steps of 5. Shown when Opens is After the shopper scrolls |
| Shows | Choice | Again after a number of days | Options: Once, on the first visit, Again after a number of days, Once per visit (browser session) |
| Days before it shows again | Slider | 7d | 1–90d, steps of 1. Shown when Shows is Again after a number of days |
| Pages | Choice | All pages | Options: All pages, Home page only, Chosen pages |
| Home page | On/off | On | Shown when Pages is Chosen pages |
| Product pages | On/off | On | Shown when Pages is Chosen pages |
| Collections, categories and search | On/off | On | Shown when Pages is Chosen pages |
| Pages and blog | On/off | Off | Shown when Pages is Chosen pages |
| Cart, account and other pages | On/off | Off | Shown when Pages is Chosen pages |

Takes the shared theme blocks: Small text above heading, Heading, Text, Buttons, Image, Spacer, Newsletter form, Discount code (see [Blocks](ref-blocks)).
