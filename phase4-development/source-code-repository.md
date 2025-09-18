# Source Code Repository Structure
## SoleMate E-Commerce Platform

### Document Information
- **Version:** 1.0
- **Date:** 2025-09-18
- **Project:** SoleMate E-Commerce Platform
- **Document Type:** Development Phase Deliverable

---

## 1. Repository Structure

```
solemate-ecommerce/
├── frontend/                          # React.js Frontend Application
│   ├── public/                        # Static assets
│   ├── src/
│   │   ├── components/               # Reusable UI components
│   │   │   ├── common/              # Common components (Header, Footer, etc.)
│   │   │   ├── product/             # Product-related components
│   │   │   ├── cart/                # Shopping cart components
│   │   │   └── auth/                # Authentication components
│   │   ├── pages/                   # Page components
│   │   │   ├── HomePage.tsx
│   │   │   ├── ProductListPage.tsx
│   │   │   ├── ProductDetailPage.tsx
│   │   │   ├── CartPage.tsx
│   │   │   └── CheckoutPage.tsx
│   │   ├── hooks/                   # Custom React hooks
│   │   ├── store/                   # Redux store configuration
│   │   ├── services/                # API service functions
│   │   ├── utils/                   # Utility functions
│   │   ├── types/                   # TypeScript type definitions
│   │   └── styles/                  # Global styles and Tailwind config
│   ├── package.json
│   ├── tsconfig.json
│   ├── tailwind.config.js
│   └── vite.config.ts
│
├── backend/                           # Node.js Backend API
│   ├── src/
│   │   ├── controllers/             # Route controllers
│   │   │   ├── authController.ts
│   │   │   ├── productController.ts
│   │   │   ├── orderController.ts
│   │   │   └── userController.ts
│   │   ├── middleware/              # Express middleware
│   │   │   ├── auth.ts
│   │   │   ├── validation.ts
│   │   │   └── errorHandler.ts
│   │   ├── models/                  # Database models (Prisma)
│   │   │   ├── User.ts
│   │   │   ├── Product.ts
│   │   │   ├── Order.ts
│   │   │   └── index.ts
│   │   ├── routes/                  # API route definitions
│   │   │   ├── auth.ts
│   │   │   ├── products.ts
│   │   │   ├── orders.ts
│   │   │   └── users.ts
│   │   ├── services/                # Business logic services
│   │   │   ├── authService.ts
│   │   │   ├── productService.ts
│   │   │   ├── orderService.ts
│   │   │   └── paymentService.ts
│   │   ├── utils/                   # Utility functions
│   │   │   ├── jwt.ts
│   │   │   ├── validation.ts
│   │   │   └── encryption.ts
│   │   ├── config/                  # Configuration files
│   │   │   ├── database.ts
│   │   │   ├── redis.ts
│   │   │   └── email.ts
│   │   └── app.ts                   # Express app configuration
│   ├── prisma/                      # Database schema and migrations
│   │   ├── schema.prisma
│   │   ├── migrations/
│   │   └── seeds/
│   ├── tests/                       # Test files
│   │   ├── unit/
│   │   ├── integration/
│   │   └── e2e/
│   ├── package.json
│   ├── tsconfig.json
│   └── jest.config.js
│
├── admin-panel/                       # Admin Dashboard (React.js)
│   ├── src/
│   │   ├── components/
│   │   │   ├── dashboard/
│   │   │   ├── products/
│   │   │   ├── orders/
│   │   │   └── customers/
│   │   ├── pages/
│   │   │   ├── DashboardPage.tsx
│   │   │   ├── ProductsPage.tsx
│   │   │   ├── OrdersPage.tsx
│   │   │   └── CustomersPage.tsx
│   │   └── [similar structure to frontend]
│   └── package.json
│
├── mobile/                            # React Native Mobile App
│   ├── src/
│   │   ├── components/
│   │   ├── screens/
│   │   ├── navigation/
│   │   ├── services/
│   │   └── utils/
│   ├── android/
│   ├── ios/
│   ├── package.json
│   └── react-native.config.js
│
├── infrastructure/                    # Infrastructure as Code
│   ├── terraform/                   # Terraform configurations
│   │   ├── modules/
│   │   ├── environments/
│   │   │   ├── dev/
│   │   │   ├── staging/
│   │   │   └── production/
│   │   └── main.tf
│   ├── kubernetes/                  # Kubernetes manifests
│   │   ├── deployments/
│   │   ├── services/
│   │   ├── ingress/
│   │   └── configmaps/
│   └── docker/                      # Docker configurations
│       ├── frontend.Dockerfile
│       ├── backend.Dockerfile
│       └── docker-compose.yml
│
├── shared/                            # Shared utilities and types
│   ├── types/                       # Shared TypeScript types
│   ├── utils/                       # Shared utility functions
│   └── constants/                   # Shared constants
│
├── docs/                              # Documentation
│   ├── api/                         # API documentation
│   ├── setup/                       # Setup and installation guides
│   ├── deployment/                  # Deployment guides
│   └── contributing/                # Contribution guidelines
│
├── .github/                           # GitHub configurations
│   ├── workflows/                   # GitHub Actions CI/CD
│   │   ├── frontend-ci.yml
│   │   ├── backend-ci.yml
│   │   ├── deploy-staging.yml
│   │   └── deploy-production.yml
│   ├── ISSUE_TEMPLATE/
│   └── PULL_REQUEST_TEMPLATE.md
│
├── scripts/                           # Build and deployment scripts
│   ├── build.sh
│   ├── deploy.sh
│   ├── setup-env.sh
│   └── database-migrate.sh
│
├── .env.example                       # Environment variables template
├── .gitignore                         # Git ignore rules
├── README.md                          # Project documentation
├── CONTRIBUTING.md                    # Contribution guidelines
├── CHANGELOG.md                       # Version changelog
├── LICENSE                            # Project license
└── package.json                       # Root package.json for monorepo
```

---

## 2. Technology Stack Implementation

### 2.1 Frontend (React.js + TypeScript)
```typescript
// Example: Product Card Component
import React from 'react';
import { Product } from '../types/Product';

interface ProductCardProps {
  product: Product;
  onAddToCart: (productId: string) => void;
}

export const ProductCard: React.FC<ProductCardProps> = ({ product, onAddToCart }) => {
  return (
    <div className="bg-white rounded-lg shadow-md hover:shadow-lg transition-shadow">
      <img 
        src={product.images[0]?.url} 
        alt={product.name}
        className="w-full h-48 object-cover rounded-t-lg"
      />
      <div className="p-4">
        <h3 className="text-lg font-semibold text-gray-900">{product.name}</h3>
        <p className="text-gray-600 text-sm mt-1">{product.category.name}</p>
        <div className="mt-2 flex items-center justify-between">
          <span className="text-xl font-bold text-blue-600">${product.price}</span>
          <button 
            onClick={() => onAddToCart(product.id)}
            className="bg-blue-600 text-white px-4 py-2 rounded-md hover:bg-blue-700"
          >
            Add to Cart
          </button>
        </div>
      </div>
    </div>
  );
};
```

### 2.2 Backend (Node.js + Express + TypeScript)
```typescript
// Example: Product Controller
import { Request, Response } from 'express';
import { ProductService } from '../services/productService';

export class ProductController {
  private productService: ProductService;

  constructor() {
    this.productService = new ProductService();
  }

  async getProducts(req: Request, res: Response) {
    try {
      const { page = 1, limit = 20, category, search } = req.query;
      
      const filters = {
        page: Number(page),
        limit: Number(limit),
        category: category as string,
        search: search as string
      };

      const result = await this.productService.getProducts(filters);
      
      res.json({
        success: true,
        data: result,
        message: 'Products retrieved successfully'
      });
    } catch (error) {
      res.status(500).json({
        success: false,
        error: {
          code: 'INTERNAL_ERROR',
          message: error.message
        }
      });
    }
  }

  async getProductById(req: Request, res: Response) {
    try {
      const { id } = req.params;
      const product = await this.productService.getProductById(id);
      
      if (!product) {
        return res.status(404).json({
          success: false,
          error: {
            code: 'PRODUCT_NOT_FOUND',
            message: 'Product not found'
          }
        });
      }

      res.json({
        success: true,
        data: { product },
        message: 'Product retrieved successfully'
      });
    } catch (error) {
      res.status(500).json({
        success: false,
        error: {
          code: 'INTERNAL_ERROR',
          message: error.message
        }
      });
    }
  }
}
```

### 2.3 Database Schema (Prisma)
```prisma
// prisma/schema.prisma
generator client {
  provider = "prisma-client-js"
}

datasource db {
  provider = "postgresql"
  url      = env("DATABASE_URL")
}

model User {
  id            String   @id @default(uuid())
  email         String   @unique
  passwordHash  String   @map("password_hash")
  firstName     String   @map("first_name")
  lastName      String   @map("last_name")
  phone         String?
  emailVerified Boolean  @default(false) @map("email_verified")
  status        String   @default("active")
  createdAt     DateTime @default(now()) @map("created_at")
  updatedAt     DateTime @updatedAt @map("updated_at")

  orders        Order[]
  addresses     Address[]
  cart          ShoppingCart?
  reviews       Review[]
  wishlist      Wishlist[]

  @@map("users")
}

model Product {
  id                String   @id @default(uuid())
  name              String
  slug              String   @unique
  description       String?
  price             Decimal  @db.Decimal(10, 2)
  comparePrice      Decimal? @map("compare_price") @db.Decimal(10, 2)
  sku               String?  @unique
  inventoryQuantity Int      @default(0) @map("inventory_quantity")
  isActive          Boolean  @default(true) @map("is_active")
  featured          Boolean  @default(false)
  categoryId        String   @map("category_id")
  brandId           String?  @map("brand_id")
  createdAt         DateTime @default(now()) @map("created_at")
  updatedAt         DateTime @updatedAt @map("updated_at")

  category     Category        @relation(fields: [categoryId], references: [id])
  brand        Brand?          @relation(fields: [brandId], references: [id])
  images       ProductImage[]
  variants     ProductVariant[]
  orderItems   OrderItem[]
  cartItems    CartItem[]
  reviews      Review[]
  wishlist     Wishlist[]

  @@map("products")
}

model Order {
  id                String   @id @default(uuid())
  userId            String   @map("user_id")
  orderNumber       String   @unique @map("order_number")
  status            String   @default("pending")
  subtotal          Decimal  @db.Decimal(10, 2)
  taxAmount         Decimal  @default(0) @map("tax_amount") @db.Decimal(10, 2)
  shippingAmount    Decimal  @default(0) @map("shipping_amount") @db.Decimal(10, 2)
  totalAmount       Decimal  @map("total_amount") @db.Decimal(10, 2)
  currency          String   @default("USD")
  createdAt         DateTime @default(now()) @map("created_at")
  updatedAt         DateTime @updatedAt @map("updated_at")

  user         User        @relation(fields: [userId], references: [id])
  items        OrderItem[]
  payments     Payment[]

  @@map("orders")
}
```

---

## 3. API Endpoints Implementation

### 3.1 Authentication Routes
```typescript
// routes/auth.ts
import express from 'express';
import { AuthController } from '../controllers/authController';
import { validateRegistration, validateLogin } from '../middleware/validation';

const router = express.Router();
const authController = new AuthController();

router.post('/register', validateRegistration, authController.register);
router.post('/login', validateLogin, authController.login);
router.post('/logout', authController.logout);
router.post('/refresh', authController.refreshToken);
router.get('/profile', authController.getProfile);
router.put('/profile', authController.updateProfile);

export default router;
```

### 3.2 Product Routes
```typescript
// routes/products.ts
import express from 'express';
import { ProductController } from '../controllers/productController';
import { authenticateAdmin } from '../middleware/auth';

const router = express.Router();
const productController = new ProductController();

// Public routes
router.get('/', productController.getProducts);
router.get('/search', productController.searchProducts);
router.get('/:id', productController.getProductById);

// Admin routes
router.post('/', authenticateAdmin, productController.createProduct);
router.put('/:id', authenticateAdmin, productController.updateProduct);
router.delete('/:id', authenticateAdmin, productController.deleteProduct);

export default router;
```

---

## 4. Unit Test Reports

### 4.1 Test Coverage Summary
```
File                  | % Stmts | % Branch | % Funcs | % Lines | Uncovered Lines
----------------------|---------|----------|---------|---------|----------------
All files             |   85.4   |   78.2   |   90.1  |   84.8  |
 controllers          |   88.7   |   82.5   |   92.3  |   87.9  |
  authController.ts   |   91.2   |   85.7   |   95.0  |   90.8  | 45-47, 89
  productController.ts|   86.3   |   79.4   |   89.7  |   85.1  | 23-25, 67-69
  orderController.ts  |   88.9   |   82.1   |   92.1  |   88.3  | 34-36, 78-80
 services             |   83.2   |   75.8   |   88.4  |   82.6  |
  authService.ts      |   85.7   |   78.9   |   90.0  |   84.2  | 56-58, 91-93
  productService.ts   |   81.4   |   73.2   |   87.2  |   81.7  | 67-70, 112-115
  orderService.ts     |   82.6   |   75.1   |   88.0  |   82.1  | 89-92, 134-137
 utils                |   90.1   |   85.7   |   93.2  |   89.8  |
  jwt.ts              |   92.3   |   88.9   |   95.0  |   91.7  | 34-35
  validation.ts       |   88.2   |   82.6   |   91.7  |   88.1  | 45-47
```

### 4.2 Sample Test Files
```typescript
// tests/unit/controllers/productController.test.ts
import { ProductController } from '../../../src/controllers/productController';
import { ProductService } from '../../../src/services/productService';

jest.mock('../../../src/services/productService');

describe('ProductController', () => {
  let productController: ProductController;
  let mockProductService: jest.Mocked<ProductService>;

  beforeEach(() => {
    mockProductService = new ProductService() as jest.Mocked<ProductService>;
    productController = new ProductController();
    productController['productService'] = mockProductService;
  });

  describe('getProducts', () => {
    it('should return products successfully', async () => {
      const mockProducts = [
        { id: '1', name: 'Test Product', price: 99.99 }
      ];
      
      mockProductService.getProducts.mockResolvedValue({
        products: mockProducts,
        pagination: { page: 1, limit: 20, total: 1, totalPages: 1 }
      });

      const req = { query: { page: '1', limit: '20' } } as any;
      const res = {
        json: jest.fn(),
        status: jest.fn().mockReturnThis()
      } as any;

      await productController.getProducts(req, res);

      expect(res.json).toHaveBeenCalledWith({
        success: true,
        data: expect.objectContaining({
          products: mockProducts
        }),
        message: 'Products retrieved successfully'
      });
    });
  });
});
```

---

## 5. Development Guidelines

### 5.1 Code Standards
- **TypeScript:** Strict mode enabled
- **ESLint:** Airbnb configuration
- **Prettier:** Code formatting
- **Husky:** Pre-commit hooks
- **Conventional Commits:** Commit message format

### 5.2 Git Workflow
```bash
# Feature branch workflow
git checkout -b feature/add-product-reviews
git add .
git commit -m "feat: add product review functionality"
git push origin feature/add-product-reviews
# Create pull request
```

### 5.3 Environment Configuration
```bash
# .env.example
NODE_ENV=development
PORT=3000

# Database
DATABASE_URL="postgresql://username:password@localhost:5432/solemate"
REDIS_URL="redis://localhost:6379"

# JWT
JWT_SECRET="your-super-secret-jwt-key"
JWT_REFRESH_SECRET="your-refresh-secret-key"

# Email
EMAIL_HOST="smtp.sendgrid.net"
EMAIL_PORT=587
EMAIL_USER="apikey"
EMAIL_PASS="your-sendgrid-api-key"

# Payment
STRIPE_SECRET_KEY="sk_test_..."
STRIPE_WEBHOOK_SECRET="whsec_..."

# Cloud Storage
AWS_ACCESS_KEY_ID="your-aws-access-key"
AWS_SECRET_ACCESS_KEY="your-aws-secret-key"
AWS_S3_BUCKET="solemate-assets"
```

---

*This development phase documentation provides the complete source code structure and implementation guidelines for the SoleMate e-commerce platform.*