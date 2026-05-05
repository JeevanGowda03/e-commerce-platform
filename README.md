# 🛍️ E-Commerce Platform

A full-stack e-commerce web application built with the MERN stack, designed to provide a seamless and interactive shopping experience for clothing products. The platform features a modern user interface, robust backend architecture, and a comprehensive admin panel for efficient business management.

![React](https://img.shields.io/badge/React-18.3.1-61DAFB?style=for-the-badge&logo=react&logoColor=black)
![Node.js](https://img.shields.io/badge/Node.js-Express-339933?style=for-the-badge&logo=node.js&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-Database-47A248?style=for-the-badge&logo=mongodb&logoColor=white)
![TailwindCSS](https://img.shields.io/badge/Tailwind-CSS-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-Build-646CFF?style=for-the-badge&logo=vite&logoColor=white)

## 📋 Table of Contents

- [Features](#-features)
- [Tech Stack](#-tech-stack)
- [Project Structure](#-project-structure)
- [Getting Started](#-getting-started)
- [Environment Variables](#-environment-variables)
- [API Endpoints](#-api-endpoints)
- [Screenshots](#-screenshots)
- [Contributing](#-contributing)
- [License](#-license)

## ✨ Features

### 🎨 Customer Features
- **User Authentication**: Secure registration and login with JWT token-based authentication
- **Product Browsing**: Browse through a wide collection of clothing products
- **Advanced Filtering**: Filter products by category, subcategory, and search functionality
- **Product Details**: View detailed product information including images, sizes, and descriptions
- **Shopping Cart**: Add, update, and remove products from cart with real-time updates
- **Checkout Process**: Seamless checkout with multiple payment options
- **Payment Integration**: Support for both Stripe and Razorpay payment gateways
- **Order Tracking**: Track order status and view order history
- **Responsive Design**: Fully responsive UI that works on all devices
- **Newsletter Subscription**: Stay updated with latest products and offers
- **Contact & About**: Get in touch and learn more about the business

### 👨‍💼 Admin Features
- **Product Management**: Add, edit, and delete products
- **Inventory Control**: Manage product stock and availability
- **Order Management**: View and update order statuses
- **Image Upload**: Upload product images with Cloudinary integration
- **Dashboard Analytics**: Monitor sales and order statistics

### 🔐 Security Features
- Password encryption using bcrypt
- JWT token-based authentication
- Protected API routes with authentication middleware
- Input validation and sanitization

## 🛠️ Tech Stack

### Frontend
- **React 18.3.1** - UI library for building user interfaces
- **Vite** - Fast build tool and development server
- **Tailwind CSS** - Utility-first CSS framework
- **React Router DOM** - Client-side routing
- **Axios** - HTTP client for API requests
- **React Toastify** - Beautiful toast notifications

### Backend
- **Node.js** - JavaScript runtime environment
- **Express.js** - Web application framework
- **MongoDB** - NoSQL database
- **Mongoose** - MongoDB object modeling
- **JWT** - JSON Web Tokens for authentication
- **Bcrypt** - Password hashing
- **Multer** - File upload handling
- **Cloudinary** - Cloud-based image storage and management
- **Stripe** - Payment processing
- **Razorpay** - Alternative payment gateway
- **Validator** - Input validation
- **CORS** - Cross-Origin Resource Sharing
- **Dotenv** - Environment variable management

### Admin Panel
- **React 18.3.1** - UI library
- **Vite** - Build tool
- **Tailwind CSS** - Styling
- **React Router DOM** - Navigation

## 📁 Project Structure

```
E-Commerce-main/
├── frontend/           # Customer-facing React application
│   ├── src/
│   │   ├── assets/     # Static assets (images, icons)
│   │   ├── components/ # Reusable UI components
│   │   │   ├── BestSeller.jsx
│   │   │   ├── CartTotal.jsx
│   │   │   ├── Footer.jsx
│   │   │   ├── Hero.jsx
│   │   │   ├── LatestCollection.jsx
│   │   │   ├── Navbar.jsx
│   │   │   ├── NewsletterBox.jsx
│   │   │   ├── OurPolicy.jsx
│   │   │   ├── ProductItem.jsx
│   │   │   ├── RelatedProducts.jsx
│   │   │   ├── SearchBar.jsx
│   │   │   └── Title.jsx
│   │   ├── context/    # React Context for state management
│   │   │   └── ShopContext.jsx
│   │   ├── pages/      # Page components
│   │   │   ├── About.jsx
│   │   │   ├── Cart.jsx
│   │   │   ├── Collection.jsx
│   │   │   ├── Contact.jsx
│   │   │   ├── Home.jsx
│   │   │   ├── Login.jsx
│   │   │   ├── Orders.jsx
│   │   │   ├── PlaceOrder.jsx
│   │   │   ├── Product.jsx
│   │   │   └── Verify.jsx
│   │   ├── App.jsx
│   │   └── main.jsx
│   ├── package.json
│   └── vite.config.js
│
├── backend/            # Node.js/Express server
│   ├── config/         # Configuration files
│   │   ├── mongodb.js
│   │   └── cloudinary.js
│   ├── controllers/    # Route controllers
│   │   ├── cartController.js
│   │   ├── orderController.js
│   │   ├── productController.js
│   │   └── userController.js
│   ├── middleware/     # Custom middleware
│   │   └── auth.js
│   ├── models/         # Database models
│   │   ├── orderModel.js
│   │   ├── productModel.js
│   │   └── userModel.js
│   ├── routes/         # API routes
│   │   ├── cartRoute.js
│   │   ├── orderRoute.js
│   │   ├── productRoute.js
│   │   └── userRoute.js
│   ├── server.js       # Entry point
│   └── package.json
│
└── admin/              # Admin panel React application
    ├── src/
    │   ├── assets/     # Admin assets
    │   ├── components/ # Admin UI components
    │   │   ├── Login.jsx
    │   │   ├── Navbar.jsx
    │   │   └── Sidebar.jsx
    │   ├── pages/      # Admin pages
    │   │   ├── Add.jsx      # Add products
    │   │   ├── List.jsx     # Product listing
    │   │   └── Orders.jsx   # Order management
    │   ├── App.jsx
    │   └── main.jsx
    ├── package.json
    └── vite.config.js
```

## 🚀 Getting Started

### Prerequisites

- Node.js (v14 or higher)
- MongoDB (local or MongoDB Atlas)
- npm or yarn package manager
- Cloudinary account (for image uploads)
- Stripe account (for payment processing)
- Razorpay account (optional, for alternative payment)

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/e-commerce.git
   cd e-commerce
   ```

2. **Install Backend Dependencies**
   ```bash
   cd backend
   npm install
   ```

3. **Install Frontend Dependencies**
   ```bash
   cd ../frontend
   npm install
   ```

4. **Install Admin Panel Dependencies**
   ```bash
   cd ../admin
   npm install
   ```

5. **Set up Environment Variables**
   
   Create a `.env` file in the `backend` directory (see [Environment Variables](#-environment-variables) section)

6. **Start the Development Servers**

   **Backend (Terminal 1):**
   ```bash
   cd backend
   npm run server
   ```

   **Frontend (Terminal 2):**
   ```bash
   cd frontend
   npm run dev
   ```

   **Admin Panel (Terminal 3):**
   ```bash
   cd admin
   npm run dev
   ```

7. **Access the Applications**
   - Frontend: `http://localhost:5173`
   - Admin Panel: `http://localhost:5174`
   - Backend API: `http://localhost:4000`

## 🔐 Environment Variables

Create a `.env` file in the `backend` directory with the following variables:

```env
# Server Configuration
PORT=4000

# Database
MONGODB_URI=your_mongodb_connection_string

# JWT Secret
JWT_SECRET=your_jwt_secret_key

# Cloudinary Configuration
CLOUDINARY_NAME=your_cloudinary_cloud_name
CLOUDINARY_API_KEY=your_cloudinary_api_key
CLOUDINARY_SECRET_KEY=your_cloudinary_secret_key

# Stripe Configuration
STRIPE_SECRET_KEY=your_stripe_secret_key

# Razorpay Configuration (Optional)
RAZORPAY_KEY_ID=your_razorpay_key_id
RAZORPAY_KEY_SECRET=your_razorpay_key_secret

# Admin Credentials
ADMIN_EMAIL=admin@example.com
ADMIN_PASSWORD=your_admin_password
```

### Getting API Keys

- **MongoDB**: Create a free cluster at [MongoDB Atlas](https://www.mongodb.com/cloud/atlas)
- **Cloudinary**: Sign up at [Cloudinary](https://cloudinary.com/)
- **Stripe**: Get your keys from [Stripe Dashboard](https://dashboard.stripe.com/)
- **Razorpay**: Get your keys from [Razorpay Dashboard](https://dashboard.razorpay.com/)

## 📡 API Endpoints

### Authentication
- `POST /api/user/register` - Register a new user
- `POST /api/user/login` - User login
- `POST /api/user/admin` - Admin login

### Products
- `GET /api/product/list` - Get all products
- `POST /api/product/add` - Add a new product (Admin only)
- `POST /api/product/remove` - Remove a product (Admin only)
- `POST /api/product/single` - Get single product details

### Cart
- `POST /api/cart/add` - Add item to cart
- `POST /api/cart/update` - Update cart item quantity
- `GET /api/cart/get` - Get user's cart

### Orders
- `POST /api/order/place` - Place a new order
- `POST /api/order/stripe` - Stripe payment
- `POST /api/order/razorpay` - Razorpay payment
- `POST /api/order/verify` - Verify payment
- `GET /api/order/userorders` - Get user orders
- `GET /api/order/list` - Get all orders (Admin only)
- `POST /api/order/status` - Update order status (Admin only)

### Customer Interface
- Home Page
- Product Collection
- Product Details
- Shopping Cart
- Checkout Page

### Admin Panel
- Dashboard
- Add Product
- Product List
- Order Management

## 🤝 Contributing

Contributions are welcome! Here's how you can help:

1. Fork the repository
2. Create a new branch (`git checkout -b feature/AmazingFeature`)
3. Make your changes
4. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
5. Push to the branch (`git push origin feature/AmazingFeature`)
6. Open a Pull Request

## 📝 License

This project is licensed under the MIT License.

## 👨‍💻 Author

Jeevan H S and team
- GitHub: [JeevanGowda03](https://github.com/JeevanGowda03)
- LinkedIn: [Jeevan H S](https://www.linkedin.com/in/jeevan-h-s-270a16266/)

## 🙏 Acknowledgments

- Design inspiration from modern e-commerce platforms
- Icons and images from respective sources
- Community support and open-source libraries

---

<div align="center">
  <p>Made with ❤️ and React</p>
  <p>⭐ Star this repository if you find it helpful!</p>
</div>
