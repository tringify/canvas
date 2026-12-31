---
title: Sections: page sections
order: 63
---

The main section of each page type. It shows that page's own content, such as the product or the bag.

## Account

Signed-out visitors see a sign-in link; signed-in shoppers see a greeting by name, their email and phone with unconfirmed ones marked, and a sign-out button.

Used on: Customer account.

**Design**

| Setting | Type | Default | Details |
|---|---|---|---|
| Colour scheme | Colour scheme | White |  |

Takes app blocks from installed apps.

## Blog

The blog page titled with the category, author or tag name when filtered, plus an optional search box and the posts in pages.

Used on: Blog author, Blog category, Blog, Blog tag.

**Content**

| Setting | Type | Default | Details |
|---|---|---|---|
| Title when none is set | Text | “Blog” |  |

**Layout**

| Setting | Type | Default | Details |
|---|---|---|---|
| Columns on desktop | Slider | 3 | 1–4, steps of 1 |
| Posts per page | Slider | 48 | 12–60, steps of 12 |
| Show search | On/off | On | Shows only while search is on for the store |

**Design**

| Setting | Type | Default | Details |
|---|---|---|---|
| Colour scheme | Colour scheme | White |  |

Takes app blocks from installed apps.

## Blog post

A blog post with categories, title, date and author, an optional featured image, the content, tags and an author note when the author has a bio.

Used on: Blog post.

**Content**

| Setting | Type | Default | Details |
|---|---|---|---|
| Show featured image | On/off | On |  |

**Layout**

| Setting | Type | Default | Details |
|---|---|---|---|
| Comments per page | Slider | 20 | 1–100, steps of 1 |

**Design**

| Setting | Type | Default | Details |
|---|---|---|---|
| Colour scheme | Colour scheme | White |  |

Takes app blocks from installed apps.

## Cart

The cart page titled Cart, with a continue shopping link once it holds items and its line items beside a summary.

Used on: Cart page.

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

## Coming soon

The store name is set in large letters across the foot with a title and message above and an email signup that only accepts addresses while collecting is on.

Used on: Coming soon.

**Content**

| Setting | Type | Default | Details |
|---|---|---|---|
| Title | Text | “Something new is coming” |  |
| Message | Text | “We're getting the store ready. Leave your email and we'll tell you when we open.” |  |

**Email signup**

| Setting | Type | Default | Details |
|---|---|---|---|
| Collect email addresses | On/off | On |  |
| Button label (blank for the standard wording) | Text |  |  |
| Consent text (blank for the standard wording) | Text |  |  |
| Email field hint (blank for the standard wording) | Text |  |  |

**Image**

| Setting | Type | Default | Details |
|---|---|---|---|
| Picture inside the store name | Image |  |  |

**Logo**

| Setting | Type | Default | Details |
|---|---|---|---|
| Logo | Image |  |  |
| Logo height | Slider | 32px | 20–80px, steps of 2. Shown when Logo is filled in |

**Design**

| Setting | Type | Default | Details |
|---|---|---|---|
| Colour scheme | Colour scheme | White |  |

## Create account

Account creation page using a one-time code sent to email or phone; it shows a notice instead when registration is closed.

Used on: Create account.

**Design**

| Setting | Type | Default | Details |
|---|---|---|---|
| Colour scheme | Colour scheme | White |  |

## Custom content entry

One custom content entry with its name as the title and each filled field listed under its label; empty ones are left out.

Used on: Custom content entry.

**Layout**

| Setting | Type | Default | Details |
|---|---|---|---|
| Content width | Slider | 800px | 560–1200px, steps of 40 |

**Design**

| Setting | Type | Default | Details |
|---|---|---|---|
| Colour scheme | Colour scheme | White |  |

Takes app blocks from installed apps.

## Custom content list

All entries of one custom content type as cards showing the first image whole and the name, with an optional search box and page links.

Used on: Custom content list.

**Layout**

| Setting | Type | Default | Details |
|---|---|---|---|
| Columns on desktop | Slider | 4 | 2–6, steps of 1 |
| Columns on phones | Choice | 2 columns | Options: 1 column, 2 columns |
| Items per page | Slider | 48 | 12–60, steps of 12 |
| Show search | On/off | On | Shows only while search is on for the store |

**Design**

| Setting | Type | Default | Details |
|---|---|---|---|
| Colour scheme | Colour scheme | White |  |

## Gift card

Shows a gift card's status, balance, original value, expiry and message, with the code masked unless opened from the delivery email link, and a shop link while active.

Used on: Gift card.

**Design**

| Setting | Type | Default | Details |
|---|---|---|---|
| Colour scheme | Colour scheme | White |  |

## List page

A titled list page of items in a grid with an optional search box and paging.

Used on: All brands, All categories, All collections, All vendors.

**Content**

| Setting | Type | Default | Details |
|---|---|---|---|
| Title when none is set | Text | “Browse” |  |
| Show product count | On/off | On |  |

**Layout**

| Setting | Type | Default | Details |
|---|---|---|---|
| Columns on desktop | Slider | 4 | 2–6, steps of 1 |
| Columns on phones | Choice | 2 columns | Options: 1 column, 2 columns |
| Items per page | Slider | 48 | 12–60, steps of 12 |
| Paging | Choice | Same as theme setting | Options: Same as theme setting, Page numbers, Load more button, Infinite scroll |
| Show search | On/off | On | Shows only while search is on for the store |

**Design**

| Setting | Type | Default | Details |
|---|---|---|---|
| Colour scheme | Colour scheme | White |  |

## Maintenance

A maintenance message with the store name faint across the foot; with checking on, it looks again every 30 seconds and offers a button when the store is back.

Used on: Maintenance.

**Content**

| Setting | Type | Default | Details |
|---|---|---|---|
| Title | Text | “We'll be back soon” |  |
| Message | Text | “We're making a few improvements. Please check back shortly.” |  |
| Check back automatically | On/off | On |  |

**Logo**

| Setting | Type | Default | Details |
|---|---|---|---|
| Logo | Image |  |  |
| Logo height | Slider | 32px | 20–80px, steps of 2. Shown when Logo is filled in |

**Design**

| Setting | Type | Default | Details |
|---|---|---|---|
| Colour scheme | Colour scheme | White |  |

## Order tracking

A form asking for an order number and contact detail to send a code, plus a fold-out form for people who already have one.

Used on: Track an order.

**Design**

| Setting | Type | Default | Details |
|---|---|---|---|
| Colour scheme | Colour scheme | White |  |

## Page

A page or policy text with an optional title and the content, followed by any extra blocks.

Used on: Page, Page: contact (alternate template), Policy pages.

**Content**

| Setting | Type | Default | Details |
|---|---|---|---|
| Show title | On/off | On |  |

**Layout**

| Setting | Type | Default | Details |
|---|---|---|---|
| Content width | Slider | 800px | 560–1200px, steps of 40 |

**Design**

| Setting | Type | Default | Details |
|---|---|---|---|
| Colour scheme | Colour scheme | White |  |

Takes app blocks from installed apps.

## Page not found

The page-not-found screen showing 404, a heading and text, a search box when store search is on, and a link back to the shop.

Used on: Page not found (404).

**Content**

| Setting | Type | Default | Details |
|---|---|---|---|
| Heading | Text | “Page not found” |  |
| Text | Text | “The page you're looking for doesn't exist or has moved.” |  |

**Design**

| Setting | Type | Default | Details |
|---|---|---|---|
| Colour scheme | Colour scheme | White |  |

## Password page

A password page with the store name drawn in outline across the foot, a title and message, and a form that shows an error for a wrong password.

Used on: Password page.

**Content**

| Setting | Type | Default | Details |
|---|---|---|---|
| Title | Text | “Opening soon” |  |
| Message | Text | “Enter the password to visit the store.” |  |

**Logo**

| Setting | Type | Default | Details |
|---|---|---|---|
| Logo | Image |  |  |
| Logo height | Slider | 32px | 20–80px, steps of 2. Shown when Logo is filled in |

**Design**

| Setting | Type | Default | Details |
|---|---|---|---|
| Colour scheme | Colour scheme | White |  |

## Product

The product page with gallery, price and options; an optional sticky bar offers add to cart, and buying is blocked until every option is chosen or when sold out.

Used on: Product page, Product page: focus (alternate template), Product page: stacked (alternate template), Product page: thumbs (alternate template), Product page: wide (alternate template).

**Layout**

| Setting | Type | Default | Details |
|---|---|---|---|
| Page layout | Choice | Classic: gallery beside the details | Options: Classic: gallery beside the details, Stacked images, details stay in view, Large image with a thumbnail rail, Wide carousel, details below, Focus: one large image, more photos below |
| Media width | Slider | 58% | 35–70%, steps of 1 |
| Image gallery | Choice | Grid | Options: Grid, Slider with thumbnails, Slider with thumbnails beside it, One column of large images. Shown when Page layout is Classic: gallery beside the details |
| Image position | Choice | Left | Options: Left, Right. Shown when Page layout is Classic: gallery beside the details or Stacked images, details stay in view or Large image with a thumbnail rail or Focus: one large image, more photos below |
| Image shape | Choice | Each image's own shape | Options: Each image's own shape, Square, Portrait, Tall, Landscape |
| Keep product details in view while scrolling | On/off | On | Shown when Page layout is Classic: gallery beside the details or Large image with a thumbnail rail or Wide carousel, details below or Focus: one large image, more photos below |

**Sticky add to cart**

| Setting | Type | Default | Details |
|---|---|---|---|
| Sticky add to cart | On/off | On |  |
| Where to show the bar | Choice | Phones only | Options: Phones only, All screens. Shown when Sticky add to cart is On |
| Variant picking in the bar | Choice | Automatic (inline for one option, sheet otherwise) | Options: Off, Automatic (inline for one option, sheet otherwise), Always open a sheet. Shown when Sticky add to cart is On |
| Inline values limit | Slider | 6 | 3–8, steps of 1. Shown when Variant picking in the bar is Automatic (inline for one option, sheet otherwise) |
| Show quantity in the bar | On/off | On | Shown when Sticky add to cart is On |
| Show wishlist button in the bar | On/off | On | Shown when Sticky add to cart is On |
| Show variant image | On/off | On | Shown when Sticky add to cart is On |

**Design**

| Setting | Type | Default | Details |
|---|---|---|---|
| Colour scheme | Colour scheme | White |  |

**Blocks**

- **Breadcrumbs**:
  - Show (On/off, default On)
- **Vendor**:
  - Show (On/off, default On)
  - Link to the vendor's page (On/off, default On)
- **Title**:
  - Show (On/off, default On)
- **Star rating**:
  - Show (On/off, default On)
- **Price**:
  - Show (On/off, default On)
  - Show lowest price in the last 30 days (On/off, default On)
  - Show shipping price per item (On/off, default Off)
- **Price notes**:
  - Tax note (On/off, default On)
  - Duty note (On/off, default On)
- **Stock status**:
  - Show (On/off, default On)
  - Show stock count (Choice, default Never, Options: Never, When stock is low, Always)
- **Available offers**:
  - Heading (Text, default “Available offers”)
  - Layout (Choice, default Scrolling row, Options: Scrolling row, List)
  - Show conditions (On/off, default On)
  - Show end date (On/off, default On)
- **Variant picker**:
  - Show (On/off, default On)
- **Buy buttons**:
  - Show quantity (On/off, default On)
  - Show Buy it now (On/off, default On)
- **Express checkout**:
  - Show (On/off, default On)
- **Description**:
  - Show (On/off, default On)
- **SKU**:
  - Show (On/off, default On)
- **Text**:
  - Text (Formatted text)
- **Collapsible tab**:
  - Heading (Text, default “Shipping and returns”)
  - Text (Formatted text)
  - Open by default (On/off, default Off)
- **Share**:
  - Button label (Text)
- **Divider**:
  - Show (On/off, default On)

Takes app blocks from installed apps.

## Product list

A product listing with optional breadcrumbs, title banner and toolbar, plus filters and sorting and the product grid.

Used on: Brand page, Category page, Collection page, Shop (all products), Vendor page.

**Layout**

| Setting | Type | Default | Details |
|---|---|---|---|
| Filter layout | Choice | Sidebar | Options: Sidebar, Filter bar above products, Drawer |
| Product layout | Choice | Grid | Options: Grid, Editorial (large lead product), List |
| Columns on desktop | Slider | 4 | 2–5, steps of 1 |
| Columns on phones | Choice | 2 columns | Options: 1 column, 2 columns |
| Items per page | Slider | 48 | 12–60, steps of 12 |
| Cards show the filtered variant | On/off | On | When a shopper filters by an option, each card shows the matching variant: its photo and price. Off: cards always show the product as a whole |
| Paging | Choice | Same as theme setting | Options: Same as theme setting, Page numbers, Load more button, Infinite scroll |

**Design**

| Setting | Type | Default | Details |
|---|---|---|---|
| Colour scheme | Colour scheme | White |  |

**Blocks**

- **Breadcrumbs**:
  - Show (On/off, default On)
- **Title and description**:
  - Title when none is set (Text, default “All products”)
  - Show description (On/off, default On)
  - Show image banner (On/off, default Off)
- **Toolbar**:
  - Show product count (On/off, default On)
  - Show search within these products (On/off, default On)
  - Show sorting (On/off, default On)

Up to 10 blocks. Takes app blocks from installed apps.

## Search

A search page with a box that suggests as the shopper types when predictive search is on, and filtered product results.

Used on: Search results.

**Layout**

| Setting | Type | Default | Details |
|---|---|---|---|
| Filter layout | Choice | Drawer | Options: Sidebar, Filter bar above products, Drawer |
| Product layout | Choice | Grid | Options: Grid, Editorial (large lead product), List |
| Columns on desktop | Slider | 4 | 2–5, steps of 1 |
| Items per page | Slider | 48 | 12–60, steps of 12 |
| Cards show the filtered variant | On/off | On | When a shopper filters by an option, each card shows the matching variant: its photo and price. Off: cards always show the product as a whole |
| Paging | Choice | Same as theme setting | Options: Same as theme setting, Page numbers, Load more button, Infinite scroll |

**Design**

| Setting | Type | Default | Details |
|---|---|---|---|
| Colour scheme | Colour scheme | White |  |

## Sign in

Sign-in page where shoppers use a one-time code sent to their email or phone, whichever the store allows.

Used on: Sign in.

**Design**

| Setting | Type | Default | Details |
|---|---|---|---|
| Colour scheme | Colour scheme | White |  |

## Store unavailable

A page shown when the store cannot respond, with a logo, heading and text, a way to try again and the store name across the foot.

Used on: Store unavailable.

**Content**

| Setting | Type | Default | Details |
|---|---|---|---|
| Heading | Text | “Temporarily unavailable” |  |
| Text | Text | “The store can't be reached right now. Please try again in a few minutes.” |  |

**Logo**

| Setting | Type | Default | Details |
|---|---|---|---|
| Logo | Image |  |  |
| Logo height | Slider | 32px | 20–80px, steps of 2. Shown when Logo is filled in |

**Design**

| Setting | Type | Default | Details |
|---|---|---|---|
| Colour scheme | Colour scheme | White |  |

## Wishlist

Saved products in a grid with remove and move to cart buttons and a clear button; a notice shows when wishlists are off or sign-in is required.

Used on: Wishlist.

**Layout**

| Setting | Type | Default | Details |
|---|---|---|---|
| Columns on desktop | Slider | 4 | 2–5, steps of 1 |
| Columns on tablets | Slider | 3 | 1–4, steps of 1 |
| Columns on phones | Slider | 2 | 1–2, steps of 1 |

**Product cards**

| Setting | Type | Default | Details |
|---|---|---|---|
| Show the saved variant's options | On/off | On |  |
| Remove button | Choice | Text link | Options: Text link, Icon in the card's corner |
| Remove from wishlist after moving to cart | On/off | On |  |

**Design**

| Setting | Type | Default | Details |
|---|---|---|---|
| Colour scheme | Colour scheme | White |  |
| Card colour scheme | Colour scheme |  |  |

**Empty state**

| Setting | Type | Default | Details |
|---|---|---|---|
| Heading | Text | “Your wishlist is empty.” |  |
| Text | Text |  |  |
| Button label | Text | “Continue shopping” |  |
| Link | Link |  |  |
