# Full-Stack E-Commerce Application

A complete e-commerce platform built with React, Node.js, and MongoDB featuring user authentication, product management, shopping cart, and payment integration.

## Features

- **User Authentication**: Register, login, and JWT-based authentication
- **Product Management**: Browse, search, and filter products (Admin can create/update/delete)
- **Shopping Cart**: Add items, update quantities, and manage cart
- **Payment Integration**: Stripe payment processing for secure checkout
- **Order Management**: View order history and track order status
- **Responsive Design**: Modern UI that works on all devices

## Tech Stack

- **Frontend**: React, React Router, Axios, Stripe Elements
- **Backend**: Node.js, Express, MongoDB, Mongoose
- **Authentication**: JWT (JSON Web Tokens)
- **Payment**: Stripe
- **Database**: MongoDB

## Prerequisites

- Node.js (v14 or higher)
- MongoDB (local installation or MongoDB Atlas)
- Stripe account (for payment processing)

## Installation

### Backend Setup

1. Navigate to the backend directory:
```bash
cd backend
```

2. Install dependencies:
```bash
npm install
```

3. Create a `.env` file in the backend directory:
```env
PORT=5000
MONGODB_URI=mongodb://localhost:27017/ecommerce
JWT_SECRET=your_jwt_secret_key_here
STRIPE_SECRET_KEY=sk_test_your_stripe_secret_key_here
STRIPE_PUBLISHABLE_KEY=pk_test_your_stripe_publishable_key_here
```

4. Start MongoDB (if running locally):
```bash
# On Windows (if MongoDB is installed as a service, it should start automatically)
# Or use MongoDB Compass

# On macOS/Linux
mongod
```

5. Start the backend server:
```bash
npm run dev
```

The backend server will run on `http://localhost:5000`

### Frontend Setup

1. Navigate to the frontend directory:
```bash
cd frontend
```

2. Install dependencies:
```bash
npm install
```

3. Create a `.env` file in the frontend directory:
```env
REACT_APP_API_URL=http://localhost:5000/api
REACT_APP_STRIPE_PUBLISHABLE_KEY=pk_test_your_stripe_publishable_key_here
```

4. Start the frontend development server:
```bash
npm start
```

The frontend will run on `http://localhost:3000`

## Stripe Setup

1. Sign up for a Stripe account at https://stripe.com
2. Get your API keys from the Stripe Dashboard:
   - Test Secret Key (starts with `sk_test_`)
   - Test Publishable Key (starts with `pk_test_`)
3. Add these keys to your `.env` files as shown above

## Usage

### Creating an Admin User

To create an admin user, you can use MongoDB Compass or MongoDB shell:

```javascript
// Connect to MongoDB and use the ecommerce database
use ecommerce

// Insert an admin user (password will be hashed automatically on first login/register)
// Or you can manually create one through the registration endpoint
```

Note: The first user you create can be manually updated to admin role in MongoDB:
```javascript
db.users.updateOne(
  { email: "admin@example.com" },
  { $set: { role: "admin" } }
)
```

### Testing Payments

Use Stripe test card numbers:
- Success: `4242 4242 4242 4242`
- Decline: `4000 0000 0000 0002`
- Use any future expiry date, any CVC, and any ZIP code

## Project Structure

```
e-commerce platform/
├── backend/
│   ├── models/          # MongoDB models (User, Product, Cart, Order)
│   ├── routes/          # API routes (auth, products, cart, orders, payments)
│   ├── middleware/      # Authentication middleware
│   ├── server.js        # Express server setup
│   └── package.json
├── frontend/
│   ├── public/          # Static files
│   ├── src/
│   │   ├── components/  # React components
│   │   ├── pages/       # Page components
│   │   ├── context/     # React context (AuthContext)
│   │   └── App.js       # Main app component
│   └── package.json
└── README.md
```

## API Endpoints

### Authentication
- `POST /api/auth/register` - Register new user
- `POST /api/auth/login` - Login user
- `GET /api/auth/me` - Get current user (protected)

### Products
- `GET /api/products` - Get all products (with pagination, search, filter)
- `GET /api/products/:id` - Get single product
- `POST /api/products` - Create product (admin only)
- `PUT /api/products/:id` - Update product (admin only)
- `DELETE /api/products/:id` - Delete product (admin only)

### Cart
- `GET /api/cart` - Get user's cart (protected)
- `POST /api/cart/items` - Add item to cart (protected)
- `PUT /api/cart/items/:itemId` - Update cart item quantity (protected)
- `DELETE /api/cart/items/:itemId` - Remove item from cart (protected)
- `DELETE /api/cart` - Clear cart (protected)

### Orders
- `GET /api/orders` - Get user's orders (protected)
- `GET /api/orders/:id` - Get single order (protected)
- `POST /api/orders` - Create order from cart (protected)

### Payments
- `POST /api/payments/create-intent` - Create Stripe payment intent (protected)

## Development

### Backend Development
```bash
cd backend
npm run dev  # Uses nodemon for auto-restart
```

### Frontend Development
```bash
cd frontend
npm start  # Starts React development server
```

## Production Build

### Frontend
```bash
cd frontend
npm run build
```

The build folder will contain the production-ready files.

## Security Notes

- Never commit `.env` files to version control
- Use strong JWT secrets in production
- Always use HTTPS in production
- Keep Stripe keys secure and never expose secret keys
- Implement rate limiting for production
- Add input validation and sanitization
- Use environment-specific configurations

## License

This project is open source and available for educational purposes.



