# Your online store on Loom21

Set up a shop on the web that sells straight from your Loom21 stock, takes Bitcoin (Lightning and on-chain) and card payments, and turns every paid order into an invoice. No coding and no web hosting needed.

**What you need**
- A Loom21 account and the **Administrator** role (only Administrators see the online store).
- At least one payment provider set up (Bitcoin or card).
- Products with stock in a store (warehouse).

**Where it is:** main menu → **Online store**.

---

## 1. Create your storefront

1. Go to **Online store** and press **New storefront**.
2. Enter a **Name**. Your store's first address is made from this name; you can change the address later (see section 9).
3. Press **Save**.

The storefront opens with a menu on the left: **Setup** (General, Catalog & stock, Payments & shipping, Domains, Developer), **Look** (Look & SEO), **Content** (Pages, Journal) and **Inbox** (Messages). Press **Save** after changing fields; pictures save as soon as you upload them.

How many storefronts you can have depends on your plan:

| Free | Starter | Growth | Pro | Custom |
|---|---|---|---|---|
| 1 | 1 | 3 | 10 | unlimited |

---

## 2. General

| Field | What it does |
|---|---|
| **Name** | Your store's name. |
| **Enabled** | Turn the store off at any time. While it's off, nobody can buy. |
| **Support email** | Shown to buyers. Empty = your company email. |
| **Buyer email language** | English or Bulgarian. Sets the language of the receipt email **and of the store's own texts** (buttons, checkout). Write your pages and posts in the same language. |
| **Contact form** / **Commission form** | Off by default. Turn on to let visitors write to you from the store. |
| **Send messages to** | Where messages are emailed. Empty = your support email. |
| **Show brands in the store** | Shows each product's brand and adds a brand filter (Market theme). Off by default. |

---

## 3. Catalog & stock

| Field | What it does |
|---|---|
| **Store** | The warehouse whose stock the shop sells. Required. |
| **Price list** | Sets the prices and the currency. Empty = your default price list. |
| **Stock display** | Show "In stock / Low stock / Out of stock", the **Exact quantity**, or nothing (**Hidden**). |
| **Low-stock threshold** | When "Low stock" appears. |
| **Max quantity per line** | The most of one item a buyer can order at once (1–1000). |
| **Reservation time** | How long items stay held for a buyer during checkout (5–60 minutes). |
| **Max units held at once** | A cap on how much stock can be held in open checkouts. |

### Put products in the shop

Products don't appear until you publish them.

- **One product:** open the product → **Storefront** tab → tick **Published on storefront**, check the **Address (slug)**, write a **Public description** (Markdown, up to 4000 characters), and press **Save storefront settings**. This tab has its own save button; the product's normal Save doesn't save it.
- **Many products:** in the product list, select them and press **Publish to storefront** (or **Unpublish**).
- **Categories:** Settings → Categories → **Address on storefronts (slug)**. Filled from the name if empty.
- **Custom fields:** Settings → Custom fields → open a field → **Show on storefront** to show it on product pages (for example size or year).

### Filters for your shop (Market theme)

With the **Market** theme, shoppers can narrow your products by category, price and availability, plus:

- **Your own attributes**, such as size, colour or material: Settings → Custom fields → open the field → turn on **Show on storefront**, then **Use as a store filter**. Up to 5 fields can be store filters.
- **Brand:** turn on **Show brands in the store** in **General**. Uses the brand set on each product.

Filters appear in a sidebar on computers and behind a **Filters** button on phones. A filtered page has its own address, so shoppers can share it; search engines index only the unfiltered pages. Shoppers can also choose 24 or 48 products per page.

**Quick add:** in Market, a product card has an **Add** button that puts one in the cart without opening the product. It appears on products that have a price above 0 and can be bought now.

---

## 4. Payments & shipping

**Payment methods:** tick the ways buyers can pay and drag them into order. Only providers you have turned on in your payment provider settings appear; if none are on, press **Set one up**.

- **Bitcoin (Lightning, on-chain):** the buyer pays from a QR code right on your store's page. Settles instantly to your own wallet, no chargebacks.
- **Card:** the buyer is sent to a secure Loom21 payment page.

**Shipping methods:** press **Add shipping method** for each option: **Name**, **Price** (flat, before VAT) and **Needs an address** (untick for pick-up). Each shipping method appears as a line on the invoice.

**Prices in sats** appear next to your prices only when the store takes Bitcoin (Lightning or on-chain is ticked) and **Hide bitcoin prices** is off in Settings → General. A card-only store shows no sats anywhere. Hiding sats doesn't stop Bitcoin payments: to refuse Bitcoin, untick Lightning and on-chain.

Before you open the store, make a real €1 test order by Lightning and by card.

---

## 5. Look & SEO

### Theme

Pick a theme card:

- **Default**: simple and clean, for any shop.
- **Gallery**: for art and handmade work.
- **Market**: for shops with many products. Search in the header, your categories as tiles on the front page, filters, product cards with a stock badge, and quick add to cart.

A private theme made for you appears here too, marked **Private**. **See it live** on a theme card opens a demo store in that theme, so you can browse a full catalogue before you choose.

**Theme settings:**

| Setting | Plan |
|---|---|
| **Accent colour** | All plans |
| **Colours**: light or dark as the device, or always light | All plans |
| **Fonts**: Classic / Modern | Starter |
| **Picture shape**: Square, Portrait 4:5, Portrait 3:4 (Gallery, Market) | Starter |
| **Product cards**: Plain, Mat, Bordered (Gallery) | Starter |
| **Paper texture** (Gallery) | Starter |
| **Product grid**: Compact / Comfortable (Market) | Starter |
| **Prices in sats on product cards** (Market; only when the store takes Bitcoin, see section 4) | Starter |

On Free you can try the Starter settings in **Preview**, but they aren't saved. **Preview** opens your store with the unsaved look in a new tab for 15 minutes (save the storefront once first). **Reset to theme defaults** undoes your changes.

### Front page

Every theme uses the hero picture, tagline, hero link and spotlights below; each shows only when you've set it. In **Market** they're shorter, so your products stay near the top: the hero picture sits beside your tagline with the hero link as a button, or the tagline and button show as a slim band if there's no picture. Up to 3 spotlights follow, then your categories as tiles, new products and products available now. With none of these set, a Market front page starts with the categories.

- **Hero picture:** the large picture at the top. JPEG, PNG or WebP up to 10 MB; at least 2560 px wide looks best. Saved as soon as it uploads.
- **Tagline:** a short line under it (up to 300 characters, 3 lines).
- **Hero link** and **Caption:** where the picture leads (a page of your store or an https:// address) and the link text.
- **Spotlights:** up to 3 tiles under the picture for a new collection, an event or a sale. Press **Add spotlight**: picture (cropped 4:3), **Eyebrow** (small line above, 40 characters), **Title** (80), **Leads to** (a category, product, page, post or web address), **From** and **Switches off on** dates, **Active**. Up to 6 kept, 3 shown at once; drag to reorder. A spotlight without a picture isn't shown.

### The rest

- **Search engines:** the title (120 characters) and description (300) Google shows.
- **Social links:** up to 10 https:// links.
- **Footer text:** up to 500 characters.
- **Logo:** your account's logo (Starter and up). Change it in General settings.

---

## 6. Pages

Under **Pages**, write each page in Markdown (**Write / Preview**), add pictures with **Insert image**, tick **Published**, and save.

- **Content pages:** About us, How it's made, Commissions, Workshops, Contact. Publish only the ones you need.
- **Legal pages:** Terms and conditions, Privacy policy, Returns and withdrawal, Shipping, Seller details. An online shop must have these. Press **Insert starter template** to begin, then fill in your details. **The templates are a starting point, not legal advice:** have them checked before you open. Pages you haven't written are flagged.

---

## 7. Journal

A blog for news, new work and the story behind it. **New post** → **Title**, **Address**, **Excerpt**, **Cover**, **Text**, and **Works in this post** (up to 12 of your published products, shown under the post). Save the draft once before adding pictures. A **Publish date** in the future schedules the post. Up to 500 posts on every plan; the journal has an RSS feed.

---

## 8. Messages

### Commission form questions

When the **Commission form** is on, **General** shows the form's questions. Name, email and the message are always asked. Add up to 8 questions of your own: short answer, long answer, number, date, or a choice from a list (2–10 answers). Each can be required and can have a help line shown under it. Drag to reorder, then press **Save**.

Write the questions in your store's language. Resetting to the default questions goes back to budget and wanted-by date. Every message keeps the questions as they were when it was sent, so changing them later doesn't change old messages.

### Your inbox

If you turned on the contact or commission form, messages arrive under **Messages** and by email (reply-to is the visitor). **Reply** opens your email app and marks the message replied. Filter by Inbox, New, Replied, Archived, Spam. Loom21 never emails visitors itself, except the buyer's receipt.

Spam is deleted after 30 days, other messages after 24 months.

---

## 9. Your store's address and your own domain

### Your free address

Every store gets an address like **`yourname.loom21.shop`**, ready at once, on every plan. See it under **Domains** → **Your store's address**. It's made from the storefront's name when you create the store. Renaming the store later doesn't change it.

**Change the address:** under **Domains**, press **Change** next to your address, type the new name (English letters a–z, digits and hyphens, 3–40 characters) and save. You can change it up to 5 times a day. Some names are reserved (such as `www`, `shop` or `admin`) and each name can belong to one store only.

Links to the old address stop working at once, and nothing redirects them. Update links you've shared, QR codes, social profiles and printed material. For 30 days the old name stays reserved for your account: any of your stores can take it back, but no one else can use it. After that, anyone can take it. The same applies to the address of a store you delete.

### Your own domain (Starter and up)

Use an address on your own domain, such as `shop.example.com` or `www.example.com`. Up to 5 per storefront.

1. Go to **Domains** → **Custom domains**, type the domain in **Domain** and press **Add domain**.
2. The admin shows two records. Sign in where your domain's DNS is managed (the company you bought the domain from, or Cloudflare) and add both exactly as shown:

   | Type | Name | Value |
   |---|---|---|
   | CNAME | `shop.example.com` | `stores.loom21.shop` |
   | TXT | `_loom21-verify.shop.example.com` | `loom21-…` (copy it from the admin) |

   Some DNS providers want only the first part of the name (`shop`, `_loom21-verify.shop`). If your DNS is on Cloudflare, set the CNAME to **DNS only** (grey cloud).
3. Press **Check**. Loom21 also checks by itself every 10 minutes for 48 hours. DNS changes can take from a few minutes to a few hours.
4. When the status says **Verified**, the HTTPS certificate is ready and your store opens on your domain.

**Statuses:** **Verified** = working. **Pending** = records found, the certificate is being issued. **Not found yet** = the records aren't visible yet.

| If it says | Do this |
|---|---|
| CNAME missing | Add the CNAME record, or wait for DNS to update. |
| CNAME wrong | The CNAME must point to `stores.loom21.shop`, nothing else. Delete any other record (A, AAAA, CNAME) for the same name. |
| TXT missing / TXT wrong | Add the TXT record and copy the value again, without extra spaces or quotes. |
| DNS error / provider error | Wait a while and press **Check** again. If it lasts, contact support. |

**Only subdomains.** `example.com` on its own (without `www.` or `shop.`) can't point to the store. Use `www.example.com` and set a redirect from `example.com` to `www.example.com` at your domain provider.

After 48 hours the automatic check stops; press **Check** after fixing the records. **Remove** takes the domain off; the store may still answer on it for up to 5 minutes.

---

## 10. Developer (only for your own website)

You don't need this section for a store at `…loom21.shop` or your own domain. It's for running the store software on your own server, building your own shop, or adding a Buy button to an existing website.

- **Publishable key:** lets a website read your catalogue and take orders. **Roll key** replaces it: "Keep the old key working for 24 hours" for a planned change, "Stop the old key now" if it leaked. Don't **Revoke** it without a new key: the store stops working.
- **Allowed websites:** the addresses (https://, no path) of your own websites that may use the key. Your Loom21 addresses are added automatically.
- **Server secret:** for a store server you run yourself. Copy it when it's shown; it isn't shown again.
- **Buy button:** **Generate a Buy button** gives you a snippet to paste into any website. Also from the product's **Storefront** tab → **Buy button for your website**.

---

## 11. Running the store

- **Orders:** a paid order becomes an issued invoice with the **Storefront** badge in Sales, and stock goes down. If a buyer paid after their reservation ran out, the sale says "Paid after the stock reservation expired — check stock for this order."
- **Receipt:** the buyer gets a receipt email in the store's language.
- **Plan limits:** paid store orders count toward your monthly order limit. A paused account takes no new orders.
- **Close temporarily:** untick **Enabled** in General.
- **Export:** **Export JSON** on the storefront list downloads all your store data: settings, pages, shipping, paid orders, messages, posts, spotlights. It's your data; take it anytime.
- "Powered by Loom21" appears at the bottom of the store.

## Before you open: checklist

- [ ] Products published, with photos, prices and public descriptions
- [ ] Payment methods ticked; €1 test paid by Lightning and by card
- [ ] Shipping methods and prices
- [ ] Legal pages written and checked; Shipping page in your store's language
- [ ] Theme, hero picture, tagline, logo
- [ ] Store opened on a phone and a computer
- [ ] Domain verified (if you use your own)
