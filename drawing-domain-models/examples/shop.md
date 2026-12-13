<!-- strict v2 -->

@ddd
domain Sales {
  context Ordering {
    aggregate Order {
      Order:
      - id uuid pk
      - customer_id uuid -> Customer : places
      - placed_at timestamp
      - status text
      OrderLine: id pk, order_id -> Order, product_id -> Catalog.Product, quantity int
    }
    aggregate Customer {
      Customer: id uuid pk, email text unique, name text
    }
  }
  context Catalog {
    Product: id uuid pk, sku text, price numeric(10,2)
    Category: id uuid pk, name text, parent_id uuid -> Category
    ProductCategory: product_id -> Product, category_id -> Category
  }
}
Catalog [U, OHS, PL] -> [D, ACL] Ordering
