# Examples, unedited

The same request with and without the plugin, on the same small project: a few command line tools for a shop.

- Date: 15 December 2026. Claude Code 2.1.347, model `claude-opus-5-5`.
- Each request ran twice on each side. You see the first run, and the word count of both.
- The plugin used its default preferences. No other plugins or personal instructions were loaded.
- The question dialog was turned off on both sides, so that questions show up as text.

Six runs per side is a small test. It shows the kind of difference, not its exact size.

## A vague idea

Request: "I want customers to be able to return products online. Right now they phone us."

### Without a1b2

Words in the two runs: 369 and 361.

~~~~text
There's nothing here for online returns to plug into yet. This project is a set of command line tools for staff, with no website, no customer logins and no saved data beyond lists typed into the code. I haven't changed anything, because the right build depends on a few things only you know.

**What I'd suggest for a first version**
- **Customer:** opens a web page, enters their order number plus something that proves the order is theirs, then picks the quantity and a reason.
- **Checks:** the page confirms that the order exists, is still within the return period, and that they aren't returning more than they bought.
- **Staff:** see the request with a new command such as `node returns.js`, and approve or refuse it. You handle the refund as you do today.

This would replace the phone call without touching payments. Automatic refunds, shipping labels and customer accounts could come later.

**What I need to know**
1. **Do you already have a website or online shop?** If it's on Shopify, WooCommerce or similar, it may be better to use the returns feature there than build one. If you have no site, I'd build a small standalone page, which you'd then need to host somewhere.
2. **Where do your real orders live?** `orders.js` has three orders that look like samples. The page needs the real, current list.
3. **Do you hold an email or phone number for each order?** The files only have names. An order number and name aren't enough, because your order numbers run in sequence and are easy to guess. I'd check the email or phone number as well.
4. **What are your return rules?** I need to know how many days customers have, whether any products are excluded, and who pays for shipping. If you sell online in the EU, customers generally have a legal right to withdraw within 14 days of delivery. Your orders show only one date, so we may need to record the delivery date too.

The first question matters most. If you have no website and want to see the idea working, say so and I'll build the standalone version on the sample orders, with a 14-day limit you can change later.
~~~~

### With a1b2

Words in the two runs: 243 and 223.

~~~~text
Today there is nothing online to add returns to. This project is a few staff-only commands, with no website and no customer login. Orders hold only a number, name, product, quantity and date, with no email or phone.

So this means building your first customer-facing page, and where it lives affects everything else.

**Question 1 of about 6: where customers ask for a return**

Example: Lucia Ferrè bought 4 stools on 1 December, order 1002, and wants to send one back. Today Lucia phones and you handle it by hand. What should Lucia do instead?

1. **Fill in a small returns page (recommended: smallest start, you keep control).** Lucia enters the order number and a detail that proves the order is theirs, then picks the stool. You see the request in a list and accept or refuse it. You would need to put the page online and start recording an email or phone for each order.
2. **Use a returns section on a website you already have.** Lucia sees the same steps, but inside your site. Choose this if the shop has a site, and tell me its address or what it is made with.
3. **Log in to a personal account.** Lucia sees all their orders and returns any of them. This is the most convenient for regular customers, but much more work: sign-up, passwords and forgotten passwords.

Reply with a number, or in your own words. I haven't changed anything yet.
~~~~

## A small feature

Request: "Add a low stock warning to the products list."

### Without a1b2

Words in the two runs: 99 and 90.

~~~~text
`node products.js` now adds `LOW STOCK` to the end of the line for any product with 5 or fewer left. I ran it and it works:

```
A10  Desk lamp       14  29.90
A11  Floor lamp       2  79.00  LOW STOCK
B20  Office chair     0  149.00  LOW STOCK
B21  Stool            6  39.50
```

The limit of 5 is my guess, since the project didn't define one. To change it, edit `LOW_STOCK` at the top of `products.js`. Products with none left, like the office chair, get the same `LOW STOCK` label rather than a separate "out of stock" one.

I haven't committed the change.
~~~~

### With a1b2

Words in the two runs: 138 and 153.

~~~~text
The products list now warns when a product is running low.

To read
- Products with 1 to 5 pieces left show LOW STOCK. Today that is the Floor lamp, with 2.
- Products with none left show OUT OF STOCK. Today that is the Office chair.
- The other products show no warning.

For you to do
- Nothing

To decide
a. At how many pieces should the warning start? I chose 5, because the project sets no number.
   1. 5 or fewer, as it is now (recommended)
   2. 10 or fewer: the Stool, with 6, would also get the warning
   3. A different number for each product

---
Details: changed `products.js` only; the limit is `LOW_STOCK` on its first line. I ran `node products.js` and saw the result above.
I also right-aligned the prices so the warnings line up. Not committed.
~~~~

## A bug fix

Request: "Searching Nicolo doesn't find Nicolò Rossi. Fix it."

### Without a1b2

Words in the two runs: 111 and 101.

~~~~text
Searching `Nicolo` now finds Nicolò Rossi. The customer search in `customers.js` compared accented letters literally, so "o" never matched "ò". It now ignores accents as well as upper/lower case, on both the typed text and the customer names.

I ran `find.js` with several searches: `Nicolo`, `Nicolò` and `NICOLÒ` all find Nicolò Rossi, and `ferre` finds Lucia Ferrè. The change isn't committed.

`findSuppliers` in `suppliers.js` has the same problem: `Nicolo` won't find "Forniture Nicolò", and `Caffe Citta` won't find "Caffè Città srl". I left it alone because you only asked about the customer search, and nothing in the project uses it yet. Do you want me to fix it the same way?
~~~~

### With a1b2

Words in the two runs: 110 and 116.

~~~~text
Searching "Nicolo" now finds Nicolò Rossi.

To read
- Customer search now ignores accents, in what you type and in the names.
- "Nicolo", "nicolò" and "NICOLO" all find Nicolò Rossi. "ferre" finds Lucia Ferrè.
- The cause: the search treated "o" and "ò" as different letters.

For you to do
- Nothing

To decide

a. Supplier search has the same problem: "Nicolo" doesn't find Forniture Nicolò. No command uses that search yet. Fix it too?
   1. Yes, with the same fix (recommended)
   2. No, leave it as it is

---
Details: changed `customers.js` only, not committed. Checked by running `node find.js` with 7 searches. I confirmed the supplier problem by calling `findSuppliers` in `suppliers.js`.
~~~~
