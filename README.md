# 🚀 BookingPro - Complete Appointment Booking System

**Build a professional booking website in minutes! No coding required.**

BookingPro is a complete, production-ready appointment booking system built with vanilla HTML/CSS/JavaScript and Firebase. Perfect for service-based businesses: car rentals, salons, clinics, consultants, tutors, photographers, and more!

---

## ✨ Key Features

### 📝 For Customers
- **Beautiful Booking Form:** Clean, intuitive, and mobile-first design.
- **Smart Time Slots:** Visual grid to select available times.
- **Double Booking Prevention:** Automatically hides booked slots.
- **WhatsApp Integration:** Auto-send confirmation messages to customers.

### 🔐 For Admins (Business Owners)
- **Secure Login:** Firebase Authentication protects your data.
- **Real-Time Dashboard:** See Total, Confirmed, Pending, and Cancelled stats instantly.
- **Powerful Search & Filter:** Find bookings by name, status, or service type.
- **Full CRUD Management:** Edit or delete bookings directly from the dashboard.
- **Export to Excel (CSV):** Download all booking data for financial reports with one click.
- **Password Recovery:** "Forgot Password" feature included.

### 🛠️ Technical Highlights
- **Zero Backend Setup:** Powered by Firebase (Free Tier).
- **No Frameworks:** Pure HTML/CSS/JS. Easy to customize and lightweight.
- **Global Ready:** English interface, responsive on all devices.
- **Fast Deployment:** Works perfectly with GitHub Pages, Netlify, or Vercel.

---

## 🛠️ Tech Stack

- **Frontend:** HTML5, CSS3, Vanilla JavaScript
- **Backend/Database:** Firebase Firestore
- **Authentication:** Firebase Auth
- **Hosting:** GitHub Pages (Free)

---

## 🚀 Setup Instructions (5 Minutes)

Follow these simple steps to get your booking site live:

### Step 1: Create a Firebase Project
1. Go to [Firebase Console](https://console.firebase.google.com).
2. Click **"Add project"** and follow the setup wizard.
3. Disable Google Analytics (optional) to speed up setup.

### Step 2: Enable Authentication
1. In Firebase Console, go to **Build > Authentication**.
2. Click **"Get Started"**.
3. Select **"Email/Password"** provider and enable it.
4. Go to the **Users** tab and click **"Add user"**. Create your admin email and password.

### Step 3: Enable Firestore Database
1. Go to **Build > Firestore Database**.
2. Click **"Create database"**.
3. Select **"Start in test mode"** (you can secure it later).
4. Choose your preferred location (e.g., `asia-southeast1` for Asia).

### Step 4: Get Your Firebase Config
1. Go to **Project Settings** (Gear icon ⚙️).
2. Scroll down to **"Your apps"** and click the **Web icon (`</>`)**.
3. Register your app (e.g., name it "BookingPro").
4. Copy the `firebaseConfig` object provided.

### Step 5: Update the Code
1. Open `booking.html` and `admin.html` in your code editor.
2. Find the `firebaseConfig` section (around line 150).
3. Replace the existing config with your own Firebase config.

```javascript
const firebaseConfig = {
  apiKey: "YOUR_API_KEY",
  authDomain: "YOUR_PROJECT.firebaseapp.com",
  projectId: "YOUR_PROJECT_ID",
  storageBucket: "YOUR_PROJECT.appspot.com",
  messagingSenderId: "YOUR_SENDER_ID",
  appId: "YOUR_APP_ID"
};
```

### Step 6: Deploy!
Upload these files to your hosting provider (GitHub Pages, Netlify, etc.).
- `index.html` (Landing Page)
- `booking.html` (Customer Booking Form)
- `admin.html` (Admin Dashboard)

---

## 📁 File Structure

```text
appointment-booking/
├── index.html      → Landing Page (Marketing & Sales)
├── booking.html    → Public Booking Form (For Customers)
├── admin.html      → Admin Dashboard (Protected by Login)
└── README.md       → This documentation file
```

---

## 💡 Customization Guide

- **Change Services:** Edit the `<select>` options in `booking.html`.
- **Change Time Slots:** Modify the `allSlots` array in the `<script>` section of `booking.html`.
- **Change Colors:** Look for `#1a73e8` (Primary Blue) in the CSS and replace it with your brand color.
- **Change Currency:** Search for `$` and replace it with your local currency symbol.

---

## ❓ Frequently Asked Questions (FAQ)

**Q: Do I need a server?**
A: No! Firebase handles the database and authentication. You only need static hosting (like GitHub Pages).

**Q: Is Firebase really free?**
A: Yes, the free tier (Spark Plan) is generous enough for most small to medium businesses (50k reads/day, 20k writes/day).

**Q: Can I use this for multiple businesses?**
A: Yes! You can deploy this code for as many projects as you like. Just create a separate Firebase project for each.

---

## 📞 Support & Updates

- **Lifetime Free Updates:** Buy once, get all future improvements.
- **Email Support:** Need help setting up? Contact us at [Your Email Here].

---

## 📄 License

This is a premium product. You are granted a non-exclusive license to use this code for your own projects or client projects. Redistribution or resale of the source code itself is strictly prohibited.

---

**Built with ❤️ for entrepreneurs and developers.**
