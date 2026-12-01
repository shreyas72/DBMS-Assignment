# DBMS Assignment - Prof. Kiran Kumar

## Session 1

# Rule Table

| Rule | Nouns (Things) | Verbs (Actions) | What it tells you |
|------|----------------|----------------|-------------------|
| 1 | Restaurant, name, location, phone | has | Restaurant is an entity. Name, location, and phone are attributes. |
| 2 | Restaurant, menu items | offers | Restaurant and Menu Item are entities. Relationship: 1:N (One restaurant offers many items). |
| 3 | Menu, name, price, category (starter, main, dessert, drink) | has | Menu Item is an entity. Name, price, and category are attributes. |
| 4 | Customer, name, email, phone number | has | Customer is an entity. Name, email (unique), and phone number are attributes. |
| 5 | Customer, address (hostel, home, department) | has | Customer and Address are entities. Hostel, home, and department are attributes. |
| 6 | Customer, Order | places | Customer–Order is a relationship. One customer can place many orders. Every order belongs to exactly one customer. |
| 7 | Order, date, time, status (placed, prepared, delivering) | has | Order is an entity. Date, time, and status are attributes. |
| 8 | Order, Order Items, quantity, price | contains / points to | Order Item is a weak entity. Quantity and price are attributes. |
| 9 | Order, Restaurant | prepared by | Order–Restaurant is a relationship. One restaurant can prepare many orders. Every order is prepared by exactly one restaurant. |
| 10 | Order, Rider | delivers | One rider can deliver many orders (1:N). Each order is assigned at most one rider. |
| 11 | Rider, name, phone number, license number | has | Rider is an entity. Name, phone number, and license number (unique) are attributes. |
| 12 | Rider, Rider | refer / referred by | Unary relationship among riders. One rider can refer many other riders. |
| 13 | Customer, Rating, Number | may give | Rating is an entity. Number is an attribute. Decision required on whether Rating should be an entity or attribute and whether it is optional. |

---

# Validation Table

| Rule | Where is it in my diagram? | What did I draw? |
|------|---------------------------|------------------|
| 1 | RESTAURANT entity | Rectangle with attributes: restaurant_id (PK), name, location, phone. |
| 2 | RESTAURANT – MENU_ITEM | Relationship "offers", 1:N. Each menu item belongs to exactly one restaurant. |
| 3 | MENU_ITEM entity | Attributes: item_id (PK), name, price, category. |
| 4 | CUSTOMER entity | Attributes: customer_id (PK), name, email (unique), phone. |
| 5 | CUSTOMER – ADDRESS | Relationship "has", 1:N. ADDRESS attributes: address_id, label, address_text. |
| 6 | CUSTOMER – ORDER | Relationship "places", 1:N. |
| 7 | ORDER entity | Attributes: order_id (PK), order_date, order_time, status. |
| 8 | ORDER – ORDER_ITEM – MENU_ITEM | ORDER_ITEM as a weak entity. Attributes: line_no, quantity, unit_price. |
| 9 | RESTAURANT – ORDER | Relationship "prepares", 1:N. |
| 10 | RIDER – ORDER | Relationship "delivers", 1:N. Order may exist without a rider assigned. |
| 11 | RIDER entity | Attributes: rider_id (PK), name, phone, licence_no (unique). |
| 12 | RIDER – RIDER | Self-referencing relationship "refers". One rider can refer many riders. |
| 13 | ORDER – RATING | RATING as a weak entity. Attributes: stars, comment (optional). |
| 14 | ORDER – PAYMENT | Relationship "paid by", 1:1. PAYMENT attributes: payment_id, amount, method, status. |
| 15 | PROMO_CODE – ORDER | Relationship "applied to", 1:N. PROMO_CODE attributes: code, discount_value. |

---

# ER Diagram

> Add your ER diagram image here.

er-diagram.png

---

# Reflections

## Part A – Questions for the Owner

1. Why can't customer orders from different restaurants be clubbed together and delivered at the same time?

2. Rule 8 says that a customer can have three different addresses. Why can't delivery be restricted to one address to avoid confusion?

3. Rule 15 states that only one promo code can be used per order. Why can't multiple promo codes be combined so customers can order food at a lower price?

---

## Part B – Reflection

### Which rule was hardest to draw? Why?

The most difficult rules to understand and model were Rules 13, 14, and 15, related to ratings, payments, and promo codes. The main challenge was deciding whether they should be represented as entities or attributes and understanding their relationships with orders.

### Did you change your diagram after Step 3? What did you fix?

After Step 3, I made the following improvements:

- Added Address attributes.
- Added Rating attributes such as the rating number.
- Added Payment attributes including payment status, method, and amount.
- Added Promo Code monetary value and linked it with the Order entity.

### What did you learn about the difference between how a business talks and how a database thinks?

From a business perspective, focus is usually on revenue, cash flow, order volume, deliveries, and profit. Businesses are primarily concerned with operational and financial outcomes.

From a database perspective, the focus is on storing, organizing, and managing data efficiently. Databases model entities, attributes, and relationships to ensure accurate representation and retrieval of information.

A database acts as the invisible backbone of a business, supporting operations through structured and connected data.

---

## Submitted By

**H Shreyas**

**Email:** shreyas.CSFT26@race.reva.edu.in
