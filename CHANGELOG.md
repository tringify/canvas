# Changelog

All notable changes to Canvas are listed here. Canvas follows [semantic versioning](https://semver.org/).

## 1.31.2 (2026-12-24)

- Order history: the Pickup tag is a small pill beside the order number.

## 1.31.1 (2026-12-24)

- Order history: the status and payment filters are dropdowns that show the current choice and its count, so they stay on one line on phones.
- Order history: pickup orders carry a small Pickup tag, and on phones their status is labelled Pickup instead of Shipping.

## 1.31.0 (2026-12-24)

- Shopper text now comes in all 136 storefront languages, each with the plural forms that language uses.
- Counts read correctly in Arabic, Hebrew, Thai and Traditional Chinese.
- The order page shows the amount due, gift card and store credit lines in the shopper's language instead of a missing-translation message.

## 1.30.11 (2026-12-17)

- Help requests are removed from the account page: the Help requests tab, the request pages and the "Get help with this order" form are gone, with their strings.

## 1.30.10 (2026-12-17)

- Live Chat is removed: the chat button, its section and its strings are gone. Get help with this order always opens a help request about the order.

## 1.30.9 (2026-12-16)

- Live Chat has two tabs while the store's AI Sales Assistant is on: Shop, where the assistant answers questions about products, sizes and the bag, and Help, where the store's team answers. Each tab keeps its own conversation.
- When the assistant can't help, the chat moves to Help and tells the team what the shopper needs.
- Help shows the shopper's help request number once the store has it, and asks a guest for an email while nobody is online.
- Get help with this order opens the chat on that order when the store answers order questions in Live Chat.
- The chat is the same for every shopper, so pages with it stay fast.

## 1.30.8 (2026-12-15)

- The cart count in the header is right from the moment the page shows, on every page.
- The back-in-stock card keeps the same size for every shopper, so the product page does not move while it finishes loading.
- The header sets itself up again when the shopper's own header arrives.

## 1.30.7 (2026-12-14)

- In Safari, clicking an order in the account opens that order, not the last one in the list.
- Order pages show separate Return items and Exchange items buttons, each only when the store offers it. Cancel order says where the money goes.
- The cart recommendations block keeps the form token where the platform fills it for each visitor.

## 1.30.6 (2026-12-14)

- Product, cart and recommendation sections keep the form token where the platform fills it for each visitor, so these pages can be served from cache and load faster.

## 1.30.5 (2026-12-14)

- Saved hearts on product cards and product pages are marked for each shopper as the page loads, so the same page serves every shopper and stays fast.

## 1.20.4 (2026-11-28)

- Order pages no longer show a Return items button.

## 1.20.3 (2026-11-26)

- Blog author and blog tag pages: the blog list shows the author's name and bio, or the tag name, at the top.
- Custom content pages: each entry shows its name and filled fields (images whole, references as links), and each type lists its entries with page links.
- Price notes on product pages and in the bag show tax and duties only.

## 1.20.2 (2026-11-22)

- The blog list heading shows the category name on category pages and the section title everywhere else. It no longer reads the old tag field, which stores no longer provide, so the theme installs and updates again.

## 1.20.1 (2026-11-22)

- The sort menu on listing and search pages shows the sorts the store offers, in its order and under its names, in the shopper's language. The theme's own sort names are gone.

## 1.20.0 (2026-11-17)

First public release. Canvas's version numbers continue from its Theme Store listing.

- 70 sections covering every storefront page: home-page sections, product, listings, search, cart and cart drawer, account, sign-in, blog, gift cards, wishlist, the gate pages (coming soon, password, maintenance) and the overlays (cookie banner, age gate, country prompt, popups).
- 20 theme blocks for section content and footer columns.
- Three header layouts and three footer layouts.
- Three style presets: Everyday, Editorial and Night.
- Storefront text in ten languages (en, de, es, fr, it, ar, he, hi, th, zh-TW) and editor labels in five (en, de, es, fr, it).
- A demo catalog for local previews.
- MIT License.
