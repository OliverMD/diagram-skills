<!-- strict architecture -->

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
Shopper -> Shop: Places an order
Shop -> Payments: Collects payment
Shop -> Warehouse: Requests shipment

@containers After payment
boundary Shop {
  worker Shipping [Go]
  database Shipments [PostgreSQL]
  Checkout ~> Dispatch: Order paid
  Dispatch ~> Shipping: Deliver event
  Shipping -> Shipments: Save tracking code
}
Shipping -> Warehouse: Request shipment

@components Inside Checkout
boundary Checkout API {
  component Handler: Validates the basket
  component Payment adapter
  component Repository
  component Publisher
  Handler -> Payment adapter
  Handler -> Repository
  Handler -> Publisher
}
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
  Ingress -> Checkout A -> Orders
  Ingress -> Checkout B -> Orders
}

@flow Card authorisation
direction down
start Submit basket
decision Approved?
end Send receipt
end Ask for another card
Submit basket -> Authorise card -> Approved?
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
Customer: id uuid, email text unique
Order: id uuid, customer_id uuid, status text
OrderLine: id uuid, order_id uuid, product_id uuid, quantity int
Product: id uuid, sku text unique
Category: id uuid, name text
ProductCategory: product_id uuid, category_id uuid

@ddd From order to shipment
## Ordering context
### Order aggregate
Order: id, status
OrderLine: id, order_id, sku, quantity

## Shipping context
### Shipment aggregate
Shipment: id, order_number, tracking_code

## Context map
Ordering [U,OHS,PL] -> [D,ACL] Shipping
