# 🛍️ React E-Commerce Capstone Project

A fully functional **frontend e-commerce application** built using **React**, demonstrating modern frontend development concepts such as component-based architecture, routing, state management, API integration, authentication simulation, and deployment.

---

## 🚀 Live Demo
*(Add your deployed link here after Netlify/Vercel deployment)*  
Example:  
https://your-app-name.netlify.app

---

## 📌 Project Overview

This project simulates a real-world e-commerce platform where users can:

- Browse products from an external API
- View product details
- Add/remove items from cart
- Update item quantities
- Simulate user login/logout
- Complete a checkout process
- Persist cart and user session using localStorage

---

## 🎯 Key Features

### 🛍️ Product Features
- Product listing from FakeStoreAPI
- Product detail page with dynamic routing
- Filtering-ready architecture (extendable)

### 🛒 Cart System
- Add to cart functionality
- Increase/decrease quantity
- Remove items from cart
- Persistent cart using localStorage
- Real-time total price calculation

### 🔐 Authentication (Simulated)
- Login / Logout flow
- Protected checkout logic support
- User session stored in localStorage

### 💳 Checkout System
- Form validation (name, email, address, city, zip)
- Order summary display
- Success confirmation screen
- Fake order processing simulation

### ⚡ Performance Features
- Lazy loading with React Suspense
- Component-based architecture
- Optimized API calls using custom hooks

---

## 🏗️ Tech Stack

- React 18
- React Router DOM v6
- Context API (State Management)
- JavaScript (ES6+)
- HTML5 / CSS3
- FakeStoreAPI (External API)
- LocalStorage (Persistence)

---

## 📁 Project Structure


src/
│── App.js
│── index.js
│
├── components/
│ ├── Navbar/
│ ├── ProductList/
│ ├── ProductCard/
│ ├── Cart/
│ ├── Checkout/
│
├── pages/
│ ├── Home.js
│ ├── ProductDetail.js
│ ├── CartPage.js
│ ├── CheckoutPage.js
│ ├── LoginPage.js
│
├── contexts/
│ ├── CartContext.js
│ ├── AuthContext.js
│
├── hooks/
│ ├── useProducts.js
│
├── services/
│ ├── api.js
│
├── styles/
│ ├── global.css
│ ├── cart.css
│ ├── checkout.css
│ ├── product.css
│
public/
│── index.html
│── manifest.json
│── favicon.ico


---

## ⚙️ Installation & Setup

### 1. Clone the repository
```bash
git clone https://github.com/your-username/react-ecommerce-capstone.git
2. Navigate to project folder
cd react-ecommerce-capstone
3. Install dependencies
npm install
4. Run the application
npm start
🌐 API Used

This project uses:

FakeStoreAPI
https://fakestoreapi.com/

Endpoints:

/products → Get all products
/products/:id → Get product details
