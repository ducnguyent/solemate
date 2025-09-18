# Entity Relationship Diagram (ERD)
## SoleMate E-Commerce Platform Database Design

### Document Information
- **Version:** 1.0
- **Date:** 2025-09-18
- **Project:** SoleMate E-Commerce Platform
- **Document Type:** Database Design - Entity Relationship Diagram

---

## 1. Database Overview

### 1.1 Database Management System
- **Primary Database:** PostgreSQL 14+
- **Character Set:** UTF-8
- **Collation:** en_US.UTF-8
- **Time Zone:** UTC

### 1.2 Design Principles
- **Normalization:** 3rd Normal Form (3NF)
- **Referential Integrity:** Foreign key constraints
- **Data Consistency:** ACID compliance
- **Performance:** Optimized indexing strategy
- **Scalability:** Partitioning for large tables

---

## 2. Entity Relationship Diagram

### 2.1 Conceptual ERD (High-Level)

```
┌─────────────┐    ┌─────────────┐    ┌─────────────┐
│    USERS    │────│   ORDERS    │────│ ORDER_ITEMS │
└─────────────┘    └─────────────┘    └─────────────┘
       │                  │                  │
       │                  │                  │
       ▼                  ▼                  ▼
┌─────────────┐    ┌─────────────┐    ┌─────────────┐
│  ADDRESSES  │    │  PAYMENTS   │    │  PRODUCTS   │
└─────────────┘    └─────────────┘    └─────────────┘
                                             │
                                             │
                                             ▼
                                     ┌─────────────┐
                                     │ CATEGORIES  │
                                     └─────────────┘
```

### 2.2 Detailed ERD

```
                                    ┌─────────────────────────────────┐
                                    │             USERS               │
                                    │─────────────────────────────────│
                                    │ + id (UUID, PK)                │
                                    │ + email (VARCHAR, UNIQUE)       │
                                    │ + password_hash (VARCHAR)       │
                                    │ + first_name (VARCHAR)          │
                                    │ + last_name (VARCHAR)           │
                                    │ + phone (VARCHAR)               │
                                    │ + date_of_birth (DATE)          │
                                    │ + gender (VARCHAR)              │
                                    │ + email_verified (BOOLEAN)      │
                                    │ + status (VARCHAR)              │
                                    │ + created_at (TIMESTAMP)        │
                                    │ + updated_at (TIMESTAMP)        │
                                    └─────────────────────────────────┘
                                              │
                                              │ 1:N
                                              ▼
┌─────────────────────────────────┐    ┌─────────────────────────────────┐
│           ADDRESSES             │    │         USER_ROLES              │
│─────────────────────────────────│    │─────────────────────────────────│
│ + id (UUID, PK)                │    │ + id (UUID, PK)                │
│ + user_id (UUID, FK)           │────│ + user_id (UUID, FK)           │
│ + type (VARCHAR)               │    │ + role (VARCHAR)               │
│ + first_name (VARCHAR)          │    │ + created_at (TIMESTAMP)        │
│ + last_name (VARCHAR)           │    └─────────────────────────────────┘
│ + company (VARCHAR)             │
│ + address_line1 (VARCHAR)       │
│ + address_line2 (VARCHAR)       │           ┌─────────────────────────────────┐
│ + city (VARCHAR)                │           │        SHOPPING_CARTS           │
│ + state (VARCHAR)               │           │─────────────────────────────────│
│ + postal_code (VARCHAR)         │           │ + id (UUID, PK)                │
│ + country (VARCHAR)             │           │ + user_id (UUID, FK)           │
│ + is_default (BOOLEAN)          │           │ + session_id (VARCHAR)         │
│ + created_at (TIMESTAMP)        │           │ + created_at (TIMESTAMP)        │
│ + updated_at (TIMESTAMP)        │           │ + updated_at (TIMESTAMP)        │
└─────────────────────────────────┘           └─────────────────────────────────┘
                                                        │
                                                        │ 1:N
                                                        ▼
┌─────────────────────────────────┐           ┌─────────────────────────────────┐
│            ORDERS               │           │          CART_ITEMS             │
│─────────────────────────────────│           │─────────────────────────────────│
│ + id (UUID, PK)                │           │ + id (UUID, PK)                │
│ + user_id (UUID, FK)           │           │ + cart_id (UUID, FK)           │
│ + order_number (VARCHAR)        │           │ + product_id (UUID, FK)        │
│ + status (VARCHAR)              │           │ + variant_id (UUID, FK)        │
│ + subtotal (DECIMAL)            │           │ + quantity (INTEGER)           │
│ + tax_amount (DECIMAL)          │           │ + price (DECIMAL)              │
│ + shipping_amount (DECIMAL)     │           │ + created_at (TIMESTAMP)        │
│ + discount_amount (DECIMAL)     │           └─────────────────────────────────┘
│ + total_amount (DECIMAL)        │
│ + currency (VARCHAR)            │
│ + billing_address_id (UUID, FK) │
│ + shipping_address_id (UUID, FK)│
│ + created_at (TIMESTAMP)        │
│ + updated_at (TIMESTAMP)        │
└─────────────────────────────────┘
              │
              │ 1:N
              ▼
┌─────────────────────────────────┐
│          ORDER_ITEMS            │
│─────────────────────────────────│
│ + id (UUID, PK)                │
│ + order_id (UUID, FK)          │
│ + product_id (UUID, FK)        │
│ + variant_id (UUID, FK)        │
│ + quantity (INTEGER)           │
│ + price (DECIMAL)              │
│ + total (DECIMAL)              │
│ + created_at (TIMESTAMP)        │
└─────────────────────────────────┘
              │
              │ N:1
              ▼
┌─────────────────────────────────┐           ┌─────────────────────────────────┐
│           PRODUCTS              │           │         CATEGORIES              │
│─────────────────────────────────│           │─────────────────────────────────│
│ + id (UUID, PK)                │           │ + id (UUID, PK)                │
│ + name (VARCHAR)               │           │ + name (VARCHAR)               │
│ + slug (VARCHAR, UNIQUE)        │           │ + slug (VARCHAR, UNIQUE)        │
│ + description (TEXT)            │           │ + description (TEXT)            │
│ + price (DECIMAL)              │           │ + parent_id (UUID, FK)         │
│ + compare_price (DECIMAL)       │           │ + image_url (VARCHAR)           │
│ + cost_price (DECIMAL)          │           │ + is_active (BOOLEAN)          │
│ + sku (VARCHAR, UNIQUE)         │           │ + sort_order (INTEGER)         │
│ + barcode (VARCHAR)             │           │ + created_at (TIMESTAMP)        │
│ + track_inventory (BOOLEAN)     │           │ + updated_at (TIMESTAMP)        │
│ + inventory_quantity (INTEGER)  │───────────│                                │
│ + weight (DECIMAL)              │    N:1    └─────────────────────────────────┘
│ + dimensions (JSONB)            │
│ + category_id (UUID, FK)       │
│ + brand_id (UUID, FK)          │
│ + is_active (BOOLEAN)          │
│ + featured (BOOLEAN)           │
│ + seo_title (VARCHAR)          │
│ + seo_description (TEXT)       │
│ + created_at (TIMESTAMP)        │
│ + updated_at (TIMESTAMP)        │
└─────────────────────────────────┘
              │
              │ 1:N
              ▼
┌─────────────────────────────────┐
│       PRODUCT_VARIANTS          │
│─────────────────────────────────│
│ + id (UUID, PK)                │
│ + product_id (UUID, FK)        │
│ + size (VARCHAR)               │
│ + color (VARCHAR)              │
│ + material (VARCHAR)           │
│ + price (DECIMAL)              │
│ + sku (VARCHAR, UNIQUE)         │
│ + barcode (VARCHAR)             │
│ + inventory_quantity (INTEGER)  │
│ + weight (DECIMAL)              │
│ + is_active (BOOLEAN)          │
│ + created_at (TIMESTAMP)        │
│ + updated_at (TIMESTAMP)        │
└─────────────────────────────────┘

┌─────────────────────────────────┐           ┌─────────────────────────────────┐
│        PRODUCT_IMAGES           │           │           BRANDS               │
│─────────────────────────────────│           │─────────────────────────────────│
│ + id (UUID, PK)                │           │ + id (UUID, PK)                │
│ + product_id (UUID, FK)        │           │ + name (VARCHAR)               │
│ + variant_id (UUID, FK)        │           │ + slug (VARCHAR, UNIQUE)        │
│ + url (VARCHAR)                │           │ + description (TEXT)            │
│ + alt_text (VARCHAR)           │           │ + logo_url (VARCHAR)            │
│ + position (INTEGER)           │           │ + website_url (VARCHAR)         │
│ + is_primary (BOOLEAN)         │           │ + is_active (BOOLEAN)          │
│ + created_at (TIMESTAMP)        │           │ + created_at (TIMESTAMP)        │
└─────────────────────────────────┘           │ + updated_at (TIMESTAMP)        │
                                             └─────────────────────────────────┘
                                                        │
                                                        │ 1:N
                                                        ▼
                                             ┌─────────────────────────────────┐
                                             │          PAYMENTS               │
                                             │─────────────────────────────────│
                                             │ + id (UUID, PK)                │
                                             │ + order_id (UUID, FK)          │
                                             │ + payment_method (VARCHAR)      │
                                             │ + payment_gateway (VARCHAR)     │
                                             │ + transaction_id (VARCHAR)      │
                                             │ + amount (DECIMAL)              │
                                             │ + currency (VARCHAR)            │
                                             │ + status (VARCHAR)              │
                                             │ + gateway_response (JSONB)      │
                                             │ + processed_at (TIMESTAMP)      │
                                             │ + created_at (TIMESTAMP)        │
                                             └─────────────────────────────────┘

┌─────────────────────────────────┐           ┌─────────────────────────────────┐
│         REVIEWS                 │           │         WISHLIST               │
│─────────────────────────────────│           │─────────────────────────────────│
│ + id (UUID, PK)                │           │ + id (UUID, PK)                │
│ + user_id (UUID, FK)           │           │ + user_id (UUID, FK)           │
│ + product_id (UUID, FK)        │           │ + product_id (UUID, FK)        │
│ + order_id (UUID, FK)          │           │ + created_at (TIMESTAMP)        │
│ + rating (INTEGER)             │           └─────────────────────────────────┘
│ + title (VARCHAR)              │
│ + comment (TEXT)               │
│ + is_verified (BOOLEAN)        │
│ + is_approved (BOOLEAN)        │
│ + helpful_count (INTEGER)      │
│ + created_at (TIMESTAMP)        │
│ + updated_at (TIMESTAMP)        │
└─────────────────────────────────┘

┌─────────────────────────────────┐           ┌─────────────────────────────────┐
│         COUPONS                 │           │      SHIPPING_METHODS           │
│─────────────────────────────────│           │─────────────────────────────────│
│ + id (UUID, PK)                │           │ + id (UUID, PK)                │
│ + code (VARCHAR, UNIQUE)        │           │ + name (VARCHAR)               │
│ + type (VARCHAR)               │           │ + description (TEXT)            │
│ + value (DECIMAL)              │           │ + provider (VARCHAR)            │
│ + minimum_amount (DECIMAL)      │           │ + cost (DECIMAL)               │
│ + maximum_discount (DECIMAL)    │           │ + estimated_days (INTEGER)      │
│ + usage_limit (INTEGER)        │           │ + is_active (BOOLEAN)          │
│ + used_count (INTEGER)         │           │ + created_at (TIMESTAMP)        │
│ + starts_at (TIMESTAMP)        │           │ + updated_at (TIMESTAMP)        │
│ + expires_at (TIMESTAMP)       │           └─────────────────────────────────┘
│ + is_active (BOOLEAN)          │
│ + created_at (TIMESTAMP)        │
│ + updated_at (TIMESTAMP)        │
└─────────────────────────────────┘
```

---

## 3. Table Specifications

### 3.1 Core Tables

#### 3.1.1 Users Table
```sql
CREATE TABLE users (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    email VARCHAR(255) UNIQUE NOT NULL,
    password_hash VARCHAR(255) NOT NULL,
    first_name VARCHAR(100) NOT NULL,
    last_name VARCHAR(100) NOT NULL,
    phone VARCHAR(20),
    date_of_birth DATE,
    gender VARCHAR(10) CHECK (gender IN ('male', 'female', 'other')),
    email_verified BOOLEAN DEFAULT FALSE,
    status VARCHAR(20) DEFAULT 'active' CHECK (status IN ('active', 'inactive', 'suspended')),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Indexes
CREATE INDEX idx_users_email ON users(email);
CREATE INDEX idx_users_status ON users(status);
CREATE INDEX idx_users_created_at ON users(created_at);
```

#### 3.1.2 Products Table
```sql
CREATE TABLE products (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name VARCHAR(255) NOT NULL,
    slug VARCHAR(255) UNIQUE NOT NULL,
    description TEXT,
    price DECIMAL(10,2) NOT NULL CHECK (price >= 0),
    compare_price DECIMAL(10,2) CHECK (compare_price >= 0),
    cost_price DECIMAL(10,2) CHECK (cost_price >= 0),
    sku VARCHAR(100) UNIQUE,
    barcode VARCHAR(100),
    track_inventory BOOLEAN DEFAULT TRUE,
    inventory_quantity INTEGER DEFAULT 0 CHECK (inventory_quantity >= 0),
    weight DECIMAL(8,2) CHECK (weight >= 0),
    dimensions JSONB, -- {length: 10, width: 5, height: 3, unit: 'cm'}
    category_id UUID REFERENCES categories(id),
    brand_id UUID REFERENCES brands(id),
    is_active BOOLEAN DEFAULT TRUE,
    featured BOOLEAN DEFAULT FALSE,
    seo_title VARCHAR(255),
    seo_description TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Indexes
CREATE INDEX idx_products_slug ON products(slug);
CREATE INDEX idx_products_category ON products(category_id);
CREATE INDEX idx_products_brand ON products(brand_id);
CREATE INDEX idx_products_active ON products(is_active);
CREATE INDEX idx_products_featured ON products(featured);
CREATE INDEX idx_products_price ON products(price);
CREATE INDEX idx_products_name_gin ON products USING gin(to_tsvector('english', name));
```

#### 3.1.3 Orders Table
```sql
CREATE TABLE orders (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID REFERENCES users(id),
    order_number VARCHAR(50) UNIQUE NOT NULL,
    status VARCHAR(50) DEFAULT 'pending' CHECK (
        status IN ('pending', 'confirmed', 'processing', 'shipped', 'delivered', 'cancelled', 'refunded')
    ),
    subtotal DECIMAL(10,2) NOT NULL CHECK (subtotal >= 0),
    tax_amount DECIMAL(10,2) DEFAULT 0 CHECK (tax_amount >= 0),
    shipping_amount DECIMAL(10,2) DEFAULT 0 CHECK (shipping_amount >= 0),
    discount_amount DECIMAL(10,2) DEFAULT 0 CHECK (discount_amount >= 0),
    total_amount DECIMAL(10,2) NOT NULL CHECK (total_amount >= 0),
    currency VARCHAR(3) DEFAULT 'USD',
    billing_address_id UUID REFERENCES addresses(id),
    shipping_address_id UUID REFERENCES addresses(id),
    notes TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Indexes
CREATE INDEX idx_orders_user ON orders(user_id);
CREATE INDEX idx_orders_status ON orders(status);
CREATE INDEX idx_orders_created_at ON orders(created_at);
CREATE INDEX idx_orders_order_number ON orders(order_number);
```

### 3.2 Relationship Tables

#### 3.2.1 Order Items Table
```sql
CREATE TABLE order_items (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    order_id UUID REFERENCES orders(id) ON DELETE CASCADE,
    product_id UUID REFERENCES products(id),
    variant_id UUID REFERENCES product_variants(id),
    quantity INTEGER NOT NULL CHECK (quantity > 0),
    price DECIMAL(10,2) NOT NULL CHECK (price >= 0),
    total DECIMAL(10,2) GENERATED ALWAYS AS (quantity * price) STORED,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Indexes
CREATE INDEX idx_order_items_order ON order_items(order_id);
CREATE INDEX idx_order_items_product ON order_items(product_id);
```

#### 3.2.2 Cart Items Table
```sql
CREATE TABLE cart_items (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    cart_id UUID REFERENCES shopping_carts(id) ON DELETE CASCADE,
    product_id UUID REFERENCES products(id),
    variant_id UUID REFERENCES product_variants(id),
    quantity INTEGER NOT NULL CHECK (quantity > 0),
    price DECIMAL(10,2) NOT NULL CHECK (price >= 0),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    UNIQUE(cart_id, product_id, variant_id)
);

-- Indexes
CREATE INDEX idx_cart_items_cart ON cart_items(cart_id);
CREATE INDEX idx_cart_items_product ON cart_items(product_id);
```

### 3.3 Support Tables

#### 3.3.1 Categories Table
```sql
CREATE TABLE categories (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name VARCHAR(100) NOT NULL,
    slug VARCHAR(100) UNIQUE NOT NULL,
    description TEXT,
    parent_id UUID REFERENCES categories(id),
    image_url VARCHAR(500),
    is_active BOOLEAN DEFAULT TRUE,
    sort_order INTEGER DEFAULT 0,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Indexes
CREATE INDEX idx_categories_slug ON categories(slug);
CREATE INDEX idx_categories_parent ON categories(parent_id);
CREATE INDEX idx_categories_active ON categories(is_active);
CREATE INDEX idx_categories_sort ON categories(sort_order);
```

#### 3.3.2 Reviews Table
```sql
CREATE TABLE reviews (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID REFERENCES users(id),
    product_id UUID REFERENCES products(id),
    order_id UUID REFERENCES orders(id),
    rating INTEGER NOT NULL CHECK (rating >= 1 AND rating <= 5),
    title VARCHAR(255),
    comment TEXT,
    is_verified BOOLEAN DEFAULT FALSE,
    is_approved BOOLEAN DEFAULT FALSE,
    helpful_count INTEGER DEFAULT 0,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    UNIQUE(user_id, product_id, order_id)
);

-- Indexes
CREATE INDEX idx_reviews_product ON reviews(product_id);
CREATE INDEX idx_reviews_user ON reviews(user_id);
CREATE INDEX idx_reviews_rating ON reviews(rating);
CREATE INDEX idx_reviews_approved ON reviews(is_approved);
```

---

## 4. Database Constraints and Rules

### 4.1 Primary Key Constraints
- All tables use UUID as primary keys for better distribution and security
- UUIDs are generated using `gen_random_uuid()` function

### 4.2 Foreign Key Constraints
- All foreign keys have proper referential integrity
- Cascade deletes where appropriate (cart_items, order_items)
- Restrict deletes for critical references (products, users)

### 4.3 Check Constraints
- Price values must be non-negative
- Quantities must be positive
- Ratings must be between 1 and 5
- Status fields use ENUM-like constraints

### 4.4 Unique Constraints
- Email addresses must be unique
- Product SKUs must be unique
- Category and product slugs must be unique
- Order numbers must be unique

---

## 5. Indexing Strategy

### 5.1 Primary Indexes
- Primary key indexes (automatic)
- Foreign key indexes for join optimization
- Unique constraint indexes

### 5.2 Performance Indexes
- Text search indexes using GIN for product names/descriptions
- Composite indexes for common query patterns
- Partial indexes for filtered queries

### 5.3 Query-Specific Indexes
```sql
-- Product search optimization
CREATE INDEX idx_products_search ON products 
USING gin(to_tsvector('english', name || ' ' || COALESCE(description, '')));

-- Order history queries
CREATE INDEX idx_orders_user_date ON orders(user_id, created_at DESC);

-- Inventory management
CREATE INDEX idx_products_low_inventory ON products(inventory_quantity) 
WHERE track_inventory = TRUE AND inventory_quantity < 10;

-- Active products with pricing
CREATE INDEX idx_products_active_price ON products(is_active, price) 
WHERE is_active = TRUE;
```

---

## 6. Data Integrity Rules

### 6.1 Business Rules Enforcement

#### 6.1.1 Inventory Management
```sql
-- Trigger to update inventory on order confirmation
CREATE OR REPLACE FUNCTION update_inventory_on_order()
RETURNS TRIGGER AS $$
BEGIN
    IF NEW.status = 'confirmed' AND OLD.status != 'confirmed' THEN
        UPDATE products 
        SET inventory_quantity = inventory_quantity - oi.quantity
        FROM order_items oi 
        WHERE oi.order_id = NEW.id AND products.id = oi.product_id;
    END IF;
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trigger_update_inventory
    AFTER UPDATE ON orders
    FOR EACH ROW
    EXECUTE FUNCTION update_inventory_on_order();
```

#### 6.1.2 Order Number Generation
```sql
-- Function to generate unique order numbers
CREATE OR REPLACE FUNCTION generate_order_number()
RETURNS TRIGGER AS $$
BEGIN
    NEW.order_number := 'ORD-' || TO_CHAR(NOW(), 'YYYYMMDD') || '-' || 
                        LPAD(NEXTVAL('order_number_seq')::TEXT, 6, '0');
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE SEQUENCE order_number_seq START 1;

CREATE TRIGGER trigger_generate_order_number
    BEFORE INSERT ON orders
    FOR EACH ROW
    EXECUTE FUNCTION generate_order_number();
```

### 6.2 Audit Trail
```sql
-- Generic audit trail table
CREATE TABLE audit_trail (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    table_name VARCHAR(50) NOT NULL,
    record_id UUID NOT NULL,
    action VARCHAR(10) NOT NULL CHECK (action IN ('INSERT', 'UPDATE', 'DELETE')),
    old_values JSONB,
    new_values JSONB,
    changed_by UUID REFERENCES users(id),
    changed_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_audit_trail_table_record ON audit_trail(table_name, record_id);
CREATE INDEX idx_audit_trail_changed_at ON audit_trail(changed_at);
```

---

## 7. Performance Considerations

### 7.1 Query Optimization
- Use of appropriate indexes for frequent queries
- Composite indexes for multi-column filters
- Partial indexes for subset queries

### 7.2 Data Types Optimization
- UUID for primary keys (better distribution)
- DECIMAL for monetary values (precision)
- JSONB for flexible schema data
- Appropriate VARCHAR lengths

### 7.3 Partitioning Strategy
```sql
-- Partition orders table by creation date
CREATE TABLE orders_partitioned (
    LIKE orders INCLUDING ALL
) PARTITION BY RANGE (created_at);

-- Create monthly partitions
CREATE TABLE orders_2025_01 PARTITION OF orders_partitioned
    FOR VALUES FROM ('2025-01-01') TO ('2025-02-01');
```

---

## 8. Data Migration Strategy

### 8.1 Migration Scripts
- Version-controlled database migrations
- Rollback procedures for each migration
- Data validation after migrations

### 8.2 Initial Data Population
```sql
-- Insert default categories
INSERT INTO categories (name, slug, description) VALUES
('Men''s Shoes', 'mens-shoes', 'Footwear for men'),
('Women''s Shoes', 'womens-shoes', 'Footwear for women'),
('Kids'' Shoes', 'kids-shoes', 'Footwear for children'),
('Sports Shoes', 'sports-shoes', 'Athletic and sports footwear'),
('Formal Shoes', 'formal-shoes', 'Business and formal footwear');

-- Insert default shipping methods
INSERT INTO shipping_methods (name, description, cost, estimated_days) VALUES
('Standard Shipping', 'Regular delivery service', 9.99, 5),
('Express Shipping', 'Fast delivery service', 19.99, 2),
('Overnight Shipping', 'Next day delivery', 39.99, 1);
```

---

*This ERD document provides the complete database design foundation for the SoleMate e-commerce platform, ensuring data integrity, performance, and scalability.*