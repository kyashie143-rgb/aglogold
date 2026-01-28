# Firebase Hosting Guide for AngloGold Ashanti Web App

To host your React application on Firebase, follow these steps:

## 1. Install Firebase Tools
If you haven't already, install the Firebase CLI:
```bash
npm install -g firebase-tools
```

## 2. Login to Firebase
```bash
firebase login
```

## 3. Initialize Firebase in your project
Run this command in the root folder (`c:\xampp\htdocs\aglogold`):
```bash
firebase init
```
- Select **Hosting: Configure files for Firebase Hosting**.
- Choose your Firebase project.
- **IMPORTANT**: When asked "What do you want to use as your public directory?", type **`dist`** (not `public`).
- Configure as a single-page app: **Yes**.
- Set up automatic builds and deploys with GitHub: No (unless you want it).

## 4. Deploy the app
Run the build command first, then deploy:
```bash
npm run build
firebase deploy
```

---

# 🌍 Deployment Checklist (IMPORTANT)

### 1. Update Backend URL
Before running `npm run build`, open **`src/api/config.js`** and update the `your-backend-api.com` placeholder with your real backend URL (from Heroku, Render, or Ngrok).

### 2. Database Export
If you are moving to a remote database, export your local MySQL data:
1. Open XAMPP -> MySQL -> Admin (phpMyAdmin).
2. Select `aglogold` database.
3. Click **Export** -> **Go**.
4. Import this `.sql` file into your remote database.

### 3. Backend Deployment
Your `server` folder needs to be hosted on a platform that supports Node.js (like Render.com or Railway.app). Make sure to set your DB environment variables there!

---

# Backend (MySQL) Note
Firebase Hosting is for **static assets** (Frontend). Since you are using **MySQL**, you will need a place to host your Node.js server (the `server` folder). 
- If you want to keep using MySQL, you can host the backend on a service like **Render**, **Railway**, or **DigitalOcean**.
- Use **Ngrok** if you just want to demo it from your local machine to the internet!
