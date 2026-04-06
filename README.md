# Instagram Thrift Store – Database Design

 Databases Assignment

---

## What is this?

This is my ER diagram for an Instagram-based thrift and handmade product store. The assignment was to design a database that can handle products, orders, customers, payments and shipping for a small creator business that started taking orders through Instagram DMs and WhatsApp.

The diagram is made on Eraser.

---

## ER Diagram

![ER Diagram](./er-diagram.png)



---

## Entities and what they do

**Customer** – stores basic info about the buyer like name, email, phone and address. One customer can place many orders.

**Product** – every item being sold. Has a `product_type` field which is either `thrifted` or `handmade`. This is the main thing that separates the two types of products.

**ProductVariant** – this is where the actual size, color, condition and stock lives. A thrifted item will have `stock_quantity = 1` since it's a one-of-a-kind piece. A handmade item can have multiple units or multiple variants. Condition is stored here too, which makes more sense for thrifted items (excellent, good, fair, etc.).

**Order** – linked to a customer. Tracks the overall status of the order and also stores where the order came from (Instagram, WhatsApp, or website).

**OrderItem** – this is the junction table between Order and ProductVariant. One order can have multiple items, and each item stores the price at the time of purchase so historical records stay accurate even if the price changes later.

**Payment** – one payment per order. Tracks payment method (UPI, COD, card, bank transfer) and status (pending, completed, failed, refunded).

**Shipping** – one shipping record per order. Tracks the delivery status from dispatched all the way to delivered, along with the tracking number and delivery address.

---

## Relationships

| From | To | Type |
|------|----|------|
| Customer | Order | one to many |
| Product | ProductVariant | one to many |
| Order | OrderItem | one to many |
| ProductVariant | OrderItem | one to many |
| Order | Payment | one to one |
| Order | Shipping | one to one |

---

## Design decisions I made

- Kept `product_type` on the Product table instead of making two separate tables. Felt cleaner since both types share most fields.
- Used `ProductVariant` to handle the stock difference between thrifted and handmade items instead of adding weird logic to the Product table.
- Stored `price_at_purchase` in OrderItem because if a product price gets updated later, the old order should still show the original price.
- Separated Payment and Shipping from Order so the Order table doesn't become too bloated.
- `order_medium` in Order tracks whether the sale came from Instagram or WhatsApp which is specific to how this business works.
