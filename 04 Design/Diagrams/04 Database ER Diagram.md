---

excalidraw-plugin: parsed
tags: [excalidraw]

---
# Database ER Diagram

```mermaid
erDiagram

CUSTOMERS ||--o{ ADDRESSES : owns
CUSTOMERS ||--o{ PASSES : purchases
CUSTOMERS ||--o{ BOOKINGS : creates

PASSES ||--o{ BOOKINGS : consumes

WORKERS ||--o{ BOOKINGS : assigned_to

BOOKINGS ||--|| RATINGS : receives
BOOKINGS ||--o{ PHOTOS : contains
BOOKINGS ||--o{ SUPPORT_TICKETS : creates

CUSTOMERS {
    uuid id PK
    string name
    string mobile
    string email
    timestamp created_at
    timestamp updated_at
}

ADDRESSES {
    uuid id PK
    uuid customer_id FK
    string label
    string address
    string city
    string state
    string pincode
    decimal lat
    decimal lng
}

PASSES {
    uuid id PK
    uuid customer_id FK
    string plan_name
    int credits_total
    int credits_remaining
    date start_date
    date expiry_date
    string status
}

WORKERS {
    uuid id PK
    string name
    string mobile
    string category
    float rating
    boolean is_online
    string status
}

BOOKINGS {
    uuid id PK
    uuid customer_id FK
    uuid worker_id FK
    uuid pass_id FK
    string category
    string status
    timestamp scheduled_at
    timestamp started_at
    timestamp completed_at
}

RATINGS {
    uuid id PK
    uuid booking_id FK
    int score
    string review
}

PHOTOS {
    uuid id PK
    uuid booking_id FK
    string photo_url
    string type
}

SUPPORT_TICKETS {
    uuid id PK
    uuid booking_id FK
    string category
    string priority
    string status
}
```

## Business Flow

```text
CUSTOMER
    ↓
PURCHASE PASS
    ↓
CREATE BOOKING
    ↓
ASSIGN WORKER
    ↓
UPLOAD PHOTOS
    ↓
SUBMIT RATING
    ↓
RAISE SUPPORT TICKET
```

## Color Coding

```text
BLUE
-----
CUSTOMERS
ADDRESSES
PASSES

GREEN
------
WORKERS

ORANGE
-------
BOOKINGS
PHOTOS
RATINGS

PURPLE
-------
SUPPORT_TICKETS
```