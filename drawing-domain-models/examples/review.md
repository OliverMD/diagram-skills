<!-- strict v2 -->

@system Checkout
> Checkout records the order before it asks the warehouse to ship.
app Storefront [React]
boundary Shop {
  api Checkout [Go]
  database Orders [PostgreSQL]
  queue Dispatch [SQS]
}
external Payments
Storefront -> Checkout: HTTPS
Checkout -> Payments: Authorise card
Checkout -> Orders: Save order
Checkout ~> Dispatch: Order paid

@sequence Place an order
> The customer gets a receipt without waiting for shipment.
participant Storefront
participant Checkout
participant Payments
participant Orders
participant Dispatch
Storefront -> Checkout: Submit basket
Checkout -> Payments: Authorise card
Payments --> Checkout: Approved
Checkout -> Orders: Insert order
Orders --> Checkout: Committed
Checkout ~> Dispatch: Order paid
Checkout --> Storefront: Receipt

@context The shop and its partners
person Shopper
system Shop
external Warehouse
external Payments
Shopper -> Shop: Places an order
Shop -> Payments: Collects payment
Shop -> Warehouse: Requests shipment

@containers After payment
boundary Shop {
  worker Shipping [Go]
  database Shipments [PostgreSQL]
  api Checkout [Go]
  queue Dispatch [SQS]
}
external Warehouse
Checkout ~> Dispatch: Order paid
Dispatch ~> Shipping: Deliver event
Shipping -> Shipments: Save tracking code
Shipping -> Warehouse: Request shipment

@components Inside Checkout
boundary Checkout API {
  component Handler: Validates the basket
  component Payment adapter
  component Repository
  component Publisher
}
external Payments
database Orders [PostgreSQL]
queue Dispatch [SQS]
Handler -> Payment adapter
Handler -> Repository
Handler -> Publisher
Payment adapter -> Payments: HTTPS
Repository -> Orders: SQL
Publisher ~> Dispatch: Order paid

@deployment Checkout in production
region London {
  gateway Ingress
  zone East {
    server Checkout A
  }
  zone West {
    server Checkout B
  }
  database Orders [PostgreSQL]
}
Ingress -> Checkout A
Checkout A -> Orders
Ingress -> Checkout B
Checkout B -> Orders

@flow Card authorisation
direction down
start Submit basket
decision Approved?
end Send receipt
end Ask for another card
Submit basket -> Authorise card
Authorise card -> Approved?
Approved? -> Save order: Yes
Save order -> Send receipt
Approved? -> Ask for another card: No

@state Order lifecycle
start Pending
end Shipped
end Cancelled
Pending -> Paid: Authorise
Pending -> Cancelled: Decline
Paid -> Shipped: Dispatch
Paid -> Cancelled: Refund

@er Store tables
Customer: id uuid pk, email text unique
Order: id uuid pk, customer_id uuid -> Customer, status text
OrderLine: id uuid pk, order_id uuid -> Order, product_id uuid -> Product, quantity int
Product: id uuid pk, sku text unique
Category: id uuid pk, name text
ProductCategory: product_id uuid -> Product, category_id uuid -> Category

@ddd From order to shipment
context Ordering {
  aggregate Order {
    Order: id pk, status
    OrderLine: id pk, order_id -> Order, sku, quantity
  }
}
context Shipping {
  aggregate Shipment {
    Shipment: id pk, order_number, tracking_code
  }
}
Ordering [U, OHS, PL] -> [D, ACL] Shipping
