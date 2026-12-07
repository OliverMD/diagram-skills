<!-- strict notes -->
# Sales domain
## Ordering context
### Order aggregate
Order: id uuid pk, customer_id uuid -> Customer, placed_at timestamp, status text
OrderLine: id, order_id -> Order, product_id -> Product, quantity int
### Customer aggregate
Customer: id uuid, email text unique, name text
## Catalog context
Product: id uuid, sku text, price numeric(10,2)
Category:
- id uuid
- name text
- parent_id uuid -> Category
ProductCategory: product_id, category_id

Customer 1 -- * Order : places

## Context map
Catalog [U,OHS,PL] -> [D,ACL] Ordering
