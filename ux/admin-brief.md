# Nightly admin panel: brief

Status: **approved and drawn** on the Penpot pages `Admin components` and `Admin screens`. Nine screens at desktop 1440. Same palette and fonts as the shop ([design-tokens.md](design-tokens.md)), but denser and Inter-led. Cormorant Garamond is used only for page titles.

## Users and goals

**Store owner.** Checks the shop every day. Wants to see how sales are going, which orders are waiting and what is running low, in one glance. Also sets up shipping, payments and tax.

**Operations staff.** Packs and ships orders and keeps stock correct. Wants to find an order or product fast, change its state in a few clicks and see where each parcel is.

**Support staff.** Looks up a customer and their past orders to answer a question. Wants contact details, order history and notes on one screen.

## Flow

1. Sign in and land on **Home**.
2. From "Needs attention" jump to **Orders & Delivery** (orders to pack, delayed deliveries, returns) or **Inventory** (low stock).
3. In Orders, open an order, check items and delivery progress, mark it packed or shipped, print the invoice or label.
4. In Inventory, search a product, open its stock by size and correct the numbers. Add a new product, or open one to edit.
5. In Customers, search a person, open their profile and read their orders.
6. In Product insights, see which products are viewed, added to the bag, bought, returned and rated, and spot slow movers.
7. In Coupons, create a code, set who can use it and when it ends, and see how much it earned.
8. In Reviews, approve, hide or answer customer reviews.
9. In Settings, change shipping, payments, tax or team members.

## Shell (on every screen)

- Left sidebar, 240 wide, graphite: wordmark, seven items (Home, Inventory, Orders & Delivery, Customers, Coupons, Reviews, Settings), signed-in user at the bottom. Reviews shows a count badge for reviews waiting for approval.
- Top bar, 72 high: page title (serif), global search, notifications, user avatar.
- Content area on `color.page`, 40 px padding, 12-column grid.
- Add and edit product is part of Inventory, not a menu item. The Inventory item stays active while you are on it, with a "Back to inventory" link and a breadcrumb.

## Screens

1. **Home.** Four KPI cards: revenue today, orders today, orders to ship, low-stock items. A 30-day sales chart. "Needs attention" list (orders to pack, delayed deliveries, returns, low stock, reviews waiting). Recent orders table (5 rows). A "Most viewed products" card with a link to Product insights.
2. **Inventory.** Two tabs at the top: **Products** and **Insights** (screen 3). Products tab: search, filters (collection, fabric, stock level), Export CSV, Add product button. Product table with sortable columns: thumbnail, name, SKU, fabric, price, total stock, stock level, updated. Row selection with a bulk bar, pagination. A side panel for the selected product with stock by size (quantity steppers), the low-stock threshold and Save. Empty and no-results states.
3. **Product insights** (Inventory, Insights tab). A date range selector (7 days, 30 days, 90 days) and a gender and collection filter. Summary row: total product views, add-to-bag rate, purchase conversion, return rate. Ranked bar lists, each with the product thumbnail, name and a number: **Most viewed**, **Best sellers**, **Added to bag but not bought**, **Viewed a lot, sells little** (slow movers), **Most returned**, **Top rated**. A full table with sortable columns: product, views, add-to-bag, purchases, conversion, sell-through (% of stock sold), return rate, average rating, with a small trend line per row. Clicking a product opens a side panel with its funnel (views, add-to-bag, purchases), sales by size and a note such as "Size S sells out first".
4. **Add and edit product** (under Inventory). One page with sections: Basics (name, description, gender, collection, fabric), Photos (4:5 upload slots, reorder, first photo is the cover), Price and tax (price in ₹, GST rate, HSN code), Inventory (SKU, stock per size XS to XL, low-stock threshold), Care notes, Status (Draft or Active). Sticky bottom bar with Save draft, Publish and Cancel. Edit mode shows a Delete product link and an unsaved-changes note.
5. **Orders & Delivery.** Tabs: All, To pack, In transit, Delivered, Returns, with counts. Filters, date range, search, Export CSV. Orders table: order number, customer, date, items, total, payment (Paid online or COD with amount to collect), fulfilment status, delivery. A side panel for the selected order: items, address, payment, GST summary, a delivery timeline (Placed, Packed, Shipped, Out for delivery, Delivered) and actions: Mark packed, Print invoice, Print label, Cancel order, Refund. Extra statuses: Refused at door (COD, returned to origin) and Return requested with reason and an exchange-for-size option.
6. **Customers.** Search and tabs: All, New, Repeat. Table: customer, contact, city, orders, total spent, last order. A side panel for the selected customer: contact, default address, order history, internal notes.
7. **Coupons.** Tabs: Active, Scheduled, Expired. A summary row: active coupons, redemptions this month, revenue with coupons, discount given. Table: code, type, value, applies to, used (of limit), revenue, valid until, status. A create and edit side panel: code (with a Generate button), type (Percentage, Flat amount in ₹, Free shipping), value, minimum order, maximum discount, applies to (everything, a collection or chosen products), usage limit in total and per customer, start and end dates, first order only toggle, Active toggle, Save and Delete.
8. **Reviews.** Summary: average rating, rating distribution (five bars), reviews waiting for approval, replied share. Tabs: Pending, Published, Hidden. Filters: rating, product, with photos, verified purchase. List: rating shown as filled and outlined stars with the number, title and text, product, customer, date, a "Verified purchase" tag, status tag. A side panel for the selected review with the full text, order link, Approve, Hide, and a reply box that is shown on the shop. Delete asks for confirmation.
9. **Settings.** Left sub-navigation with five sections, each a form card: Store profile (name, contact, address, GSTIN), Shipping (delivery zones, rates, free-shipping threshold, courier), Payments (online payments on or off, Cash on delivery on or off with a maximum order value and fee), Taxes (default GST rate, price includes tax), Team and roles (list of members with Owner or Staff role, invite button), Notifications (which events send email). The mockup shows Shipping and Payments open; the other sections are listed in the sub-navigation only.

## Status without color

The palette is monochrome, so status is never shown by color alone. Every status is a tag with a word and an icon:

| Meaning | Look | Example |
|---|---|---|
| Needs action | Filled graphite, light text | To pack, Out of stock, Return requested |
| In progress | Outlined | Shipped, Low stock, Draft |
| Done | Light grey fill with a check icon | Delivered, In stock, Active |
| Cancelled, refused or returned | Outlined, struck-through text | Cancelled, Refused at door |

## States every screen needs

Empty (nothing yet), no results (filters too narrow), loading (flat grey rows, no shimmer) and error ("Could not load orders, try again"). Destructive actions (Cancel order, Delete product, Refund) ask for confirmation in a small dialog.

## Data used in the mockups

Sample names, cities and amounts are made up. Rupee amounts use Indian grouping, for example `₹1,24,500`. Payment types: Paid online, Cash on delivery. Courier is shown as "Standard courier" with a tracking number, not a real courier brand.

## Out of scope

Mobile and tablet admin, sign-in, automatic discounts and sales (only coupon codes are covered), review photos moderation tools beyond view and hide, content editing for the shop's hero and featured grid, analytics beyond the Home chart, real-time updates, a real permissions matrix, and the other Settings sections drawn in full.

## Components to add (Components page)

Sidebar, top bar, KPI card, status tag, table header and row (default, hover, selected), tabs, filter chip, pagination, side panel, timeline step, avatar, bar chart, form field (label, input, helper, error), select, toggle, upload slot, confirmation dialog, breadcrumb, empty state, ranked bar row (thumbnail, name, bar, number), sparkline, funnel bar, star rating (filled and outlined stars), rating distribution bar, review card, date range selector, segmented tabs. New icons from Lucide: star, eye, tag, ticket-percent, layout-dashboard, package, truck, users, settings, bell, filter, download, trending-up, more-horizontal, chevron-up, undo-2, trash-2, pencil, message-square. Reused as they are: buttons, underline input, quantity stepper, icon buttons, size chip.

## Built frames (page: Admin screens)

Admin / Home, Admin / Inventory (stock panel open), Admin / Product insights (insight panel open), Admin / Add and edit product, Admin / Orders and Delivery (order panel open), Admin / Customers (customer panel open), Admin / Coupons (coupon panel open), Admin / Reviews (review panel open), Admin / Settings (Shipping and Payments drawn; the other sections are in the sub-navigation only). Frames are 1440 wide; list screens with a panel are 1080 high, longer pages are taller.
