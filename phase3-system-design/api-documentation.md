# API Documentation
## SoleMate E-Commerce Platform REST API

### Document Information
- **Version:** 1.0
- **Date:** 2025-09-18
- **Project:** SoleMate E-Commerce Platform
- **Document Type:** API Documentation

---

## 1. API Overview

### 1.1 Base URL
- **Production:** `https://api.solemate.com/v1`
- **Staging:** `https://staging-api.solemate.com/v1`
- **Development:** `http://localhost:3000/api/v1`

### 1.2 Authentication
- **Type:** Bearer Token (JWT)
- **Header:** `Authorization: Bearer <token>`
- **Token Expiry:** 15 minutes (with refresh token)

### 1.3 Request/Response Format
- **Content-Type:** `application/json`
- **Character Encoding:** UTF-8
- **Date Format:** ISO 8601 (YYYY-MM-DDTHH:mm:ssZ)

---

## 2. Authentication Endpoints

### 2.1 User Registration
```http
POST /auth/register
```

**Request Body:**
```json
{
  "email": "user@example.com",
  "password": "SecurePass123!",
  "firstName": "John",
  "lastName": "Doe",
  "phone": "+1234567890"
}
```

**Response (201):**
```json
{
  "success": true,
  "data": {
    "user": {
      "id": "uuid",
      "email": "user@example.com",
      "firstName": "John",
      "lastName": "Doe",
      "emailVerified": false
    },
    "tokens": {
      "accessToken": "jwt_token",
      "refreshToken": "refresh_token",
      "expiresIn": 900
    }
  },
  "message": "User registered successfully"
}
```

### 2.2 User Login
```http
POST /auth/login
```

**Request Body:**
```json
{
  "email": "user@example.com",
  "password": "SecurePass123!"
}
```

### 2.3 Refresh Token
```http
POST /auth/refresh
```

**Request Body:**
```json
{
  "refreshToken": "refresh_token_here"
}
```

---

## 3. Product Endpoints

### 3.1 Get Products
```http
GET /products
```

**Query Parameters:**
- `page` (integer): Page number (default: 1)
- `limit` (integer): Items per page (default: 20, max: 100)
- `category` (string): Filter by category slug
- `brand` (string): Filter by brand slug
- `minPrice` (number): Minimum price filter
- `maxPrice` (number): Maximum price filter
- `search` (string): Search term
- `sort` (string): Sort order (price_asc, price_desc, name_asc, name_desc, newest)

**Response (200):**
```json
{
  "success": true,
  "data": {
    "products": [
      {
        "id": "uuid",
        "name": "Nike Air Max 270",
        "slug": "nike-air-max-270",
        "description": "Comfortable running shoes",
        "price": 150.00,
        "comparePrice": 180.00,
        "sku": "NIKE-AM270-001",
        "images": [
          {
            "url": "https://cdn.solemate.com/images/nike-air-max-270-1.jpg",
            "altText": "Nike Air Max 270 - Side view"
          }
        ],
        "variants": [
          {
            "id": "uuid",
            "size": "10",
            "color": "Black",
            "price": 150.00,
            "inventoryQuantity": 25
          }
        ],
        "category": {
          "id": "uuid",
          "name": "Running Shoes",
          "slug": "running-shoes"
        },
        "brand": {
          "id": "uuid",
          "name": "Nike",
          "slug": "nike"
        },
        "rating": 4.5,
        "reviewCount": 128,
        "isActive": true,
        "featured": true,
        "createdAt": "2025-09-18T10:00:00Z"
      }
    ],
    "pagination": {
      "page": 1,
      "limit": 20,
      "total": 150,
      "totalPages": 8
    }
  }
}
```

### 3.2 Get Product by ID
```http
GET /products/{id}
```

**Response (200):**
```json
{
  "success": true,
  "data": {
    "product": {
      "id": "uuid",
      "name": "Nike Air Max 270",
      "slug": "nike-air-max-270",
      "description": "Detailed product description...",
      "price": 150.00,
      "comparePrice": 180.00,
      "sku": "NIKE-AM270-001",
      "weight": 0.8,
      "dimensions": {
        "length": 30,
        "width": 20,
        "height": 15,
        "unit": "cm"
      },
      "images": [...],
      "variants": [...],
      "category": {...},
      "brand": {...},
      "reviews": [...],
      "relatedProducts": [...],
      "seoTitle": "Nike Air Max 270 - Comfortable Running Shoes",
      "seoDescription": "Shop the latest Nike Air Max 270..."
    }
  }
}
```

### 3.3 Search Products
```http
GET /products/search
```

**Query Parameters:**
- `q` (string, required): Search query
- `page`, `limit`, `category`, `brand`, etc. (same as Get Products)

---

## 4. Cart Endpoints

### 4.1 Get Cart
```http
GET /cart
```

**Headers:** `Authorization: Bearer <token>`

**Response (200):**
```json
{
  "success": true,
  "data": {
    "cart": {
      "id": "uuid",
      "items": [
        {
          "id": "uuid",
          "product": {
            "id": "uuid",
            "name": "Nike Air Max 270",
            "slug": "nike-air-max-270",
            "image": "image_url"
          },
          "variant": {
            "id": "uuid",
            "size": "10",
            "color": "Black"
          },
          "quantity": 2,
          "price": 150.00,
          "total": 300.00
        }
      ],
      "subtotal": 300.00,
      "taxAmount": 24.00,
      "shippingAmount": 9.99,
      "total": 333.99,
      "itemCount": 2
    }
  }
}
```

### 4.2 Add Item to Cart
```http
POST /cart/items
```

**Request Body:**
```json
{
  "productId": "uuid",
  "variantId": "uuid",
  "quantity": 1
}
```

### 4.3 Update Cart Item
```http
PUT /cart/items/{itemId}
```

**Request Body:**
```json
{
  "quantity": 3
}
```

### 4.4 Remove Cart Item
```http
DELETE /cart/items/{itemId}
```

---

## 5. Order Endpoints

### 5.1 Create Order
```http
POST /orders
```

**Request Body:**
```json
{
  "shippingAddress": {
    "firstName": "John",
    "lastName": "Doe",
    "addressLine1": "123 Main St",
    "addressLine2": "Apt 4B",
    "city": "New York",
    "state": "NY",
    "postalCode": "10001",
    "country": "US",
    "phone": "+1234567890"
  },
  "billingAddress": {
    // Same structure as shipping address, or null to use shipping address
  },
  "shippingMethodId": "uuid",
  "paymentMethod": {
    "type": "stripe",
    "token": "stripe_token_here"
  },
  "couponCode": "SAVE10"
}
```

**Response (201):**
```json
{
  "success": true,
  "data": {
    "order": {
      "id": "uuid",
      "orderNumber": "ORD-20250918-000001",
      "status": "confirmed",
      "items": [...],
      "subtotal": 300.00,
      "taxAmount": 24.00,
      "shippingAmount": 9.99,
      "discountAmount": 30.00,
      "total": 303.99,
      "currency": "USD",
      "shippingAddress": {...},
      "billingAddress": {...},
      "payment": {
        "method": "stripe",
        "status": "paid",
        "transactionId": "txn_123456"
      },
      "createdAt": "2025-09-18T10:00:00Z"
    }
  },
  "message": "Order created successfully"
}
```

### 5.2 Get User Orders
```http
GET /orders
```

**Query Parameters:**
- `status` (string): Filter by order status
- `page`, `limit` (pagination)

### 5.3 Get Order by ID
```http
GET /orders/{id}
```

---

## 6. User Profile Endpoints

### 6.1 Get Profile
```http
GET /auth/profile
```

### 6.2 Update Profile
```http
PUT /auth/profile
```

**Request Body:**
```json
{
  "firstName": "John",
  "lastName": "Doe",
  "phone": "+1234567890",
  "dateOfBirth": "1990-01-15",
  "gender": "male"
}
```

### 6.3 Manage Addresses
```http
GET /addresses
POST /addresses
PUT /addresses/{id}
DELETE /addresses/{id}
```

---

## 7. Admin Endpoints

### 7.1 Product Management
```http
POST /admin/products
PUT /admin/products/{id}
DELETE /admin/products/{id}
```

### 7.2 Order Management
```http
GET /admin/orders
PUT /admin/orders/{id}/status
```

**Request Body:**
```json
{
  "status": "shipped",
  "trackingNumber": "1Z999AA1234567890",
  "notes": "Package shipped via UPS"
}
```

### 7.3 Analytics
```http
GET /admin/analytics/sales
GET /admin/analytics/products
GET /admin/analytics/customers
```

---

## 8. Error Responses

### 8.1 Error Format
```json
{
  "success": false,
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Invalid input data",
    "details": [
      {
        "field": "email",
        "message": "Invalid email format"
      }
    ]
  },
  "timestamp": "2025-09-18T10:00:00Z"
}
```

### 8.2 HTTP Status Codes
- `200` - Success
- `201` - Created
- `400` - Bad Request
- `401` - Unauthorized
- `403` - Forbidden
- `404` - Not Found
- `422` - Validation Error
- `429` - Rate Limit Exceeded
- `500` - Internal Server Error

---

## 9. Rate Limiting

### 9.1 Limits
- **Authenticated Users:** 1000 requests per hour
- **Anonymous Users:** 100 requests per hour
- **Admin Users:** 5000 requests per hour

### 9.2 Headers
```http
X-RateLimit-Limit: 1000
X-RateLimit-Remaining: 999
X-RateLimit-Reset: 1234567890
```

---

## 10. Webhooks

### 10.1 Order Status Updates
```http
POST /webhooks/orders
```

**Payload:**
```json
{
  "event": "order.status_changed",
  "data": {
    "orderId": "uuid",
    "oldStatus": "processing",
    "newStatus": "shipped",
    "timestamp": "2025-09-18T10:00:00Z"
  }
}
```

---

*This API documentation provides comprehensive guidance for integrating with the SoleMate e-commerce platform APIs.*