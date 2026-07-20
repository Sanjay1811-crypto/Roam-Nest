# 🏡 RoamNest

**RoamNest** is a modern Airbnb-inspired vacation rental platform where users can explore unique stays, list their own properties, upload images, leave reviews, and discover destinations through interactive maps. Built with the **MERN backend ecosystem**, the application follows the **MVC architecture** and integrates secure authentication, AI-powered review summaries, cloud image storage, and transactional email services.

---

## 🌐 Live Demo

**🚀 Website:**
https://roam-nest.onrender.com

**💻 GitHub Repository:**
https://github.com/Sanjay1811-crypto/Roam-Nest

---

# 📖 Overview

RoamNest is a full-stack web application inspired by Airbnb that allows users to discover, list, and manage vacation rentals. The platform provides a smooth experience for property owners and travelers through secure authentication, cloud-based image management, interactive maps, review systems, and AI-generated review summaries.

The application follows the **Model-View-Controller (MVC)** architecture, ensuring clean code organization, scalability, and maintainability.

---

# ✨ Features

## 🔐 Authentication & Authorization

* User Registration
* Welcome Email using Resend
* Secure Login & Logout
* Session-Based Authentication
* Passport.js Authentication
* Password Hashing
* Flash Messages
* Protected Routes
* Owner-only Listing Management
* Author-only Review Deletion

---

## 🏠 Property Listings

* Create New Listings
* View All Listings
* Edit Existing Listings
* Delete Listings
* Property Categories
* Personal "My Listings" Dashboard

---

## 📸 Cloud Image Storage

* Upload Images using Cloudinary
* Secure Cloud Storage
* Optimized Image Delivery
* Automatic Image URL Management

---

## 🗺 Interactive Maps

* Leaflet Maps Integration
* Dynamic Property Markers
* Location Visualization
* Interactive Navigation

---

## ⭐ Reviews & Ratings

* Add Reviews
* Delete Reviews
* User Authorization
* Property Rating System

---

## 🤖 AI Review Summaries

RoamNest uses **Google Gemini AI** to generate concise summaries of customer reviews.

Whenever a new review is submitted:

* Reviews are collected automatically
* Google Gemini analyzes the feedback
* Overall sentiment is generated
* Frequently mentioned positives are highlighted
* Common concerns are summarized
* AI summary is stored in MongoDB
* Summary is displayed on the listing page

This allows visitors to quickly understand guest experiences without reading every review.

---

## 📧 Transactional Emails

RoamNest integrates **Resend** to send professional welcome emails.

Features include:

* Automatic Welcome Email
* Personalized User Greeting
* HTML Email Templates
* Reliable Email Delivery
* Server-side Error Handling

---

## 🎨 User Experience

* Responsive Bootstrap UI
* Mobile-Friendly Design
* Dynamic Flash Messages
* Clean Interface
* Easy Navigation

---

## 🛡 Security Features

* Passport.js Authentication
* Express Sessions
* Password Hashing
* Joi Validation
* Server-side Validation
* Ownership Verification
* Protected Routes
* Error Handling Middleware
* MongoDB Injection Protection

---

# 🛠 Tech Stack

| Layer          | Technologies                 |
| -------------- | ---------------------------- |
| Backend        | Node.js, Express.js          |
| Database       | MongoDB, Mongoose            |
| Frontend       | EJS, Bootstrap 5             |
| Authentication | Passport.js, Express Session |
| Cloud Storage  | Cloudinary                   |
| Maps           | Leaflet.js                   |
| AI             | Google Gemini                |
| Email Service  | Resend                       |
| Validation     | Joi                          |
| Deployment     | Render                       |

---

# 📂 Project Structure

```text
RoamNest/
│
├── controller/
│   ├── listings.js
│   ├── review.js
│   └── users.js
│
├── init/
│   ├── data.js
│   └── index.js
│
├── models/
│   ├── listing.js
│   ├── review.js
│   └── user.js
│
├── public/
│   ├── css/
│   └── js/
│
├── routes/
│   ├── listings.js
│   ├── review.js
│   └── user.js
│
├── services/
│   └── AI/
│       └── reviewSummarizer.js
│
├── utils/
│   ├── ExpressError.js
│   ├── geocode.js
│   ├── mailer.js
│   └── wrapAsync.js
│
├── views/
│   ├── includes/
│   ├── landing/
│   ├── layouts/
│   ├── listings/
│   └── users/
│
├── cloudconfig.js
├── middleware.js
├── schemas.js
├── app.js
├── package.json
└── README.md
```

---

# ⚙ Installation

## 1. Clone the Repository

```bash
git clone https://github.com/Sanjay1811-crypto/Roam-Nest.git

cd Roam-Nest
```

---

## 2. Install Dependencies

```bash
npm install
```

---

## 3. Configure Environment Variables

Create a **.env** file in the project root.

```env
ATLAS_DB_URL=your_mongodb_connection_string

SECRET=your_session_secret

CLOUD_NAME=your_cloudinary_cloud_name
CLOUD_API_KEY=your_cloudinary_api_key
CLOUD_API_SECRET=your_cloudinary_api_secret

RESEND_API_KEY=your_resend_api_key
EMAIL_FROM=your_email

GEMINI_API_KEY=your_gemini_api_key
```

---

## 4. Run the Project

```bash
npm start
```

or

```bash
node app.js
```

---

## 5. Open in Browser

```
http://localhost:3000
```

---

# 📧 Email Integration

When a new user creates an account, RoamNest automatically sends a personalized welcome email using **Resend**.

The email contains:

* Welcome message
* User name
* Platform introduction
* Getting started information

---

# 🤖 AI Review Workflow

1. User submits a review.
2. All reviews for the listing are fetched.
3. Reviews are sent to Google Gemini.
4. Gemini generates a concise summary.
5. Summary is saved in MongoDB.
6. Listing page displays the latest AI-generated summary.

---

# 🌐 Application Routes

## Listings

```
GET      /listings
GET      /listings/new
POST     /listings
GET      /listings/:id
GET      /listings/:id/edit
PUT      /listings/:id
DELETE   /listings/:id
```

---

## Reviews

```
POST     /listings/:id/reviews
DELETE   /listings/:id/reviews/:reviewId
```

---

## Users

```
GET      /signup
POST     /signup
GET      /login
POST     /login
GET      /logout
```

---

# 🏝 Property Categories

* Beach
* Mountains
* Camping
* Arctic
* Desert
* Forest
* Lake
* City
* Countryside
* Historical
* Castle
* Farm
* Luxury
* Adventure

---

# 🚀 Deployment

The application is deployed on **Render**.

**Live Website**

https://roam-nest.onrender.com

---

# 🔮 Future Enhancements

* Online Property Booking
* Wishlist Feature
* Payment Gateway Integration
* Availability Calendar
* User Profiles
* Property Search Filters
* Admin Dashboard
* Real-time Notifications
* In-App Messaging
* Email Notifications for Bookings
* Property Recommendation System

---

# 🤝 Contributing

Contributions are welcome!

```bash
# Fork the repository

# Create a feature branch
git checkout -b feature/your-feature

# Commit changes
git commit -m "feat: Add new feature"

# Push changes
git push origin feature/your-feature

# Open a Pull Request
```

---

# 👨‍💻 Author

## **Prabhakar Sanjay**

**Full Stack Developer**

### Connect with Me

**GitHub**

https://github.com/Sanjay1811-crypto

**LinkedIn**

https://www.linkedin.com/in/nuzellaprabhakarasanjay

---

# ⭐ Support

If you found this project helpful, consider giving it a **Star ⭐** on GitHub.

Your support motivates future improvements and open-source contributions.

---

# 📄 License

This project is developed for educational and portfolio purposes.

---

# ❤️ Thank You

Thank you for visiting **RoamNest**!

Happy Coding! 🚀
