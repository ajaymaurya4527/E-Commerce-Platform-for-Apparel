# MauryaShop - Full Stack MERN E-Commerce Platform

MauryaShop is a fully responsive, modern clothing and apparel e-commerce web application built using the MERN stack (MongoDB, Express.js, React.js, Node.js), styled with Tailwind CSS, and optimized with TypeScript-ready structuring. It features a complete multi-step client checkout experience and a dedicated Admin Panel dashboard for seamless store orchestration.

---

## 🚀 Features

### 🛒 Frontend Storefront
- **Dynamic Collection Gallery:** Browse comprehensive apparel product lists with modern image hover transitions.
- **Advanced Filtering & Sorting:** Real-time client-side filter mechanics sorted by category (Men, Women, Kids), sub-categories (Topwear, Bottomwear, Winterwear), and price dynamics (Low to High / High to Low).
- **Global Search:** Immediate interactive search component querying live product listings.
- **Product Details Page:** Comprehensive view containing responsive thumbnail selection galleries, explicit size selectors, detailed descriptions, and structured related-items recommendations.
- **Robust Cart Lifecycle:** Persistent item grouping state management handling custom selected sizing structures.
- **Optimized Checkout & Payments:** Fully operational multi-step delivery information collection integrated with **Cash on Delivery (COD)** and secure **Stripe API** payment gateways.

### 🛡️ Admin Dashboard
- **Product Publishing Engine:** Interface offering multi-image file uploads via Cloudinary storage, dynamic form controls for title description, sizing configurations, specific pricing parameters, and direct "Bestseller" flags.
- **Catalog Management:** Unified records tracking complete items in the database with rapid single-click removal properties.
- **Orders Control Center:** Real-time updates showcasing purchase details, detailed shipping address payloads, active payment states, and modular status controls (e.g., *Order Placed*, *Packing*, *Shipped*, *Out for delivery*, *Delivered*).

---

## 🛠️ Architecture & Tech Stack

- **Frontend:** React.js, React Router DOM, Tailwind CSS, Axios, React Toastify
- **Backend Infrastructure:** Node.js, Express.js, JSON Web Tokens (JWT), Bcrypt.js
- **Database Model:** MongoDB Atlas via Mongoose ODM Object Mapping
- **Cloud Assets Management:** Cloudinary API for production image media persistence
- **Payment Processing:** Stripe Node SDK Integration

---

## 📂 Project Structure

```text
MauryaShop/
├── admin/                  # React Vite Admin Dashboard Platform
│   ├── src/
│   │   ├── components/     # Navbar, Sidebar components
│   │   ├── pages/          # Add Product, List Products, Orders Management
│   │   └── assets/         # Dashboard visual media packs
├── backend/                # Node.js Express Core API Engine
│   ├── config/             # Database connectivity & Cloudinary setup
│   ├── controllers/        # User, Product, Cart, and Order Route Handlers
│   ├── middleware/         # Auth verification guards (User & Admin)
│   ├── models/             # Mongoose Schemas (User, Product, Order)
│   └── routes/             # REST Endpoints
└── frontend/               # React Vite Consumer E-Commerce Storefront
    ├── src/
    │   ├── components/     # Navbar, Hero, LatestCollection, ProductItem, Title, CartTotal
    │   ├── context/        # ShopContext (Global State Management, Cart actions, API handlers)
    │   ├── pages/          # Home, Collection, Product, Cart, PlaceOrder, Orders, Login
    │   └── assets/         # App logos, promotional banners, UI icons
```

---

## ⚙️ Local Setup & Installation

Follow these steps to clone and run the project locally on your machine.

### 📋 Prerequisites

Make sure you have the following installed/configured before getting started:
- [Node.js](https://nodejs.org/) (v18+ recommended) and `npm`
- [Git](https://git-scm.com/)
- A [MongoDB Atlas](https://www.mongodb.com/atlas) (or local MongoDB) connection string
- A [Cloudinary](https://cloudinary.com/) account (for product image uploads)
- A [Stripe](https://stripe.com/) account (for online card checkout)

---

### 1. Clone the Repository

```bash
git clone https://github.com/ajaymaurya4527/E-Commerce-Platform-for-Apparel.git
cd E-Commerce-Platform-for-Apparel
```

---

### 2. Backend Setup (`backend/`)

1. Navigate to the backend directory and install dependencies:
   ```bash
   cd backend
   npm install
   ```

2. Create a `.env` file inside `backend/` and add the following environment variables:
   ```env
   PORT=8000
   NODE_ENV=development
   MONGODB_URI=your_mongodb_connection_string_without_trailing_slash

   ACCESS_TOKEN_SECRET=your_access_token_secret
   ACCESS_TOKEN_EXPIRY=1d
   REFRESH_TOKEN_SECRET=your_refresh_token_secret
   REFRESH_TOKEN_EXPIRY=10d

   TOKEN_SECRET=your_admin_jwt_secret
   ADMIN_EMAIL=admin@example.com
   ADMIN_PASSWORD=your_admin_password

   CLOUDINARY_NAME=your_cloudinary_cloud_name
   CLOUDINARY_API_KEY=your_cloudinary_api_key
   CLOUDINARY_SECRET_KEY=your_cloudinary_api_secret

   STRIPE_SECRET_KEY=your_stripe_secret_key
   ```

3. **(Important for Local Development)** Update CORS origins in `backend/src/app.js` to allow your local frontend (`5173`) and admin (`5174`) ports:
   ```js
   app.use(cors({
       origin: [
           "http://localhost:5173",
           "http://localhost:5174",
           "https://mauryashop-e-commerce-frontend.vercel.app",
           "https://mauryashop-e-commerce-admin.vercel.app"
       ],
       credentials: true
   }));
   ```

4. Start the backend development server:
   ```bash
   npm run dev
   ```
   The API server will run at `http://localhost:8000`.

---

### 3. Frontend Storefront Setup (`frontend/`)

1. Open a new terminal, navigate to `frontend/`, and install dependencies:
   ```bash
   cd frontend
   npm install
   ```

2. Create a `.env` file inside `frontend/`:
   ```env
   VITE_BACKEND_URL=http://localhost:8000/api/v1
   ```

3. Start the frontend development server:
   ```bash
   npm run dev
   ```
   The storefront will be available at `http://localhost:5173`.

---

### 4. Admin Dashboard Setup (`admin/`)

1. Open another terminal, navigate to `admin/`, and install dependencies:
   ```bash
   cd admin
   npm install
   ```

2. Create a `.env` file inside `admin/`:
   ```env
   VITE_BACKEND_URL=http://localhost:8000/api/v1
   ```

3. Start the admin panel development server:
   ```bash
   npm run dev
   ```
   The admin dashboard will be available at `http://localhost:5174`. Sign in using the `ADMIN_EMAIL` and `ADMIN_PASSWORD` configured in `backend/.env`.
