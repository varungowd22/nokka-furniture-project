# Nokka Furniture

Nokka Furniture is a furniture store web project for browsing furniture, viewing product details, and ordering pieces for the home.

## Download / project archive

The complete project is included in this repository as `nokka-furniture-project-fixed.zip`.

```bash
unzip nokka-furniture-project-fixed.zip
```

Then follow the extracted project's own instructions to install dependencies and start the app.

## How it works

1. Customers browse furniture by category (sofas, beds, tables, chairs, storage, and more).
2. Product pages show photos, price, dimensions, and material details.
3. Customers add items to the cart and place an order.
4. The store manages products, stock, and orders from the admin side.

## Demo diagrams

### System architecture

```mermaid
flowchart LR
    Customer["Customer"] --> Store["Storefront<br/>catalog, product pages, cart"]
    Admin["Store admin"] --> Panel["Admin panel<br/>products, stock, orders"]
    Store --> App["Web app / API"]
    Panel --> App
    App --> DB[("Database<br/>products, orders, customers")]
    App --> Assets["Product photos<br/>and media"]
```

### Shopping flow

```mermaid
sequenceDiagram
    actor Customer
    actor Admin as Store Admin
    participant Store as Storefront
    participant App as Web app / API
    participant DB as Database
    Customer->>Store: Browse furniture categories
    Store->>App: Load products
    App->>DB: Query catalog
    DB-->>Store: Products + prices
    Customer->>Store: View product, add to cart
    Customer->>Store: Checkout / place order
    Store->>App: Submit order
    App->>DB: Save order, update stock
    App-->>Customer: Order confirmation
    Admin->>App: Review orders
    App->>DB: Fetch orders
    DB-->>Admin: Order list
    Admin->>App: Update product / stock / order status
```

### Core data model

```mermaid
erDiagram
    CATEGORY ||--o{ PRODUCT : contains
    CUSTOMER ||--o{ ORDER : places
    ORDER ||--|{ ORDER_ITEM : contains
    PRODUCT ||--o{ ORDER_ITEM : included_in
    CATEGORY {
        string name "sofas / beds / tables / chairs"
    }
    PRODUCT {
        string name
        float price
        string material
        string dimensions
        int stock
    }
    CUSTOMER {
        string name
        string phone
        string address
    }
    ORDER {
        string status
        float total
        string created_at
    }
    ORDER_ITEM {
        int quantity
        float price
    }
```
