# 🛡️ TrustShare — Area 4: Authentication & User Management

**Developer:** Alan Shiju  
**Module:** Area 4 (Frontend Client & Security Shell)  
**Tech Stack:** Next.js, React, Tailwind CSS, Axios, Lucide Icons  

---

## 📋 Overview
This branch implements the **Area 4** frontend requirements for **TrustShare**, a secure file-sharing and document management platform. It establishes the client-side authentication architecture, protected user routes, session persistence, and global API request interception required to communicate securely with the FastAPI backend.

---

## ✨ Key Features Implemented

### 1. Global JWT Interceptor (`lib/api.js`)
* Configured a centralized Axios instance with request and response interceptors.
* Automatically retrieves `trustshare_access_token` from `localStorage` and injects it as a `Bearer` token into the `Authorization` header of all outgoing API calls.
* Handles `401 Unauthorized` responses gracefully by clearing stale session tokens and redirecting users to the login screen.

### 2. Authentication Portal (`app/login/page.js`)
* Built a responsive, glassmorphism-inspired combined **Login & Registration** interface.
* Features dynamic mode switching, client-side input validation, real-time error feedback, and conditional rendering for **TOTP Multi-Factor Authentication (MFA)** verification codes.

### 3. User Profile Dashboard (`app/profile/page.js`)
* Created a protected route displaying the active user's identity metadata (username, email address, and RBAC role).
* Integrated an interactive state toggle for managing Multi-Factor Authentication (MFA) preferences.

### 4. Security Settings (`app/settings/page.js`)
* Developed an account security panel allowing users to update their credentials.
* Includes client-side password confirmation matching, strength checks, and asynchronous loading/feedback states.

### 5. Navigation & Session Controls (`components/Navbar.jsx`)
* Upgraded the global navigation bar with a dynamic, state-driven user profile dropdown menu providing quick access to `/profile`, `/settings`, and secure session logout.

---

## 🔒 Client-Side Security Architecture
* **Browser-Side Hydration:** Utilizes Next.js `'use client'` directives alongside React `useState` and `useEffect` hooks to safely interact with browser storage APIs.
* **Route Guards:** Protected routes (`/profile`, `/settings`) verify active session state on mount and immediately redirect unauthenticated visitors to `/login`.

---

## 📂 Modified & Added Files
```text
frontend/
├── app/
│   ├── login/
│   │   └── page.js        # Combined Login, Register, & MFA verification UI
│   ├── profile/
│   │   └── page.js        # Protected User Profile & MFA status view
│   └── settings/
│       └── page.js        # Account security & password update interface
├── components/
│   └── Navbar.jsx         # Dynamic user dropdown & logout handler
└── lib/
    └── api.js             # Axios instance with automated JWT Bearer injection
```

---

## 🚀 Local Setup & Testing

1. **Navigate to the frontend directory:**
   ```bash
   cd frontend
   ```

2. **Install dependencies:**
   ```bash
   npm install
   ```

3. **Configure environment variables:**
   Ensure your `.env.local` points to the running FastAPI backend:
   ```env
   NEXT_PUBLIC_API_URL=http://localhost:8000
   ```

4. **Start the development server:**
   ```bash
   npm run dev
   ```

5. **Access the application:**
   Open `http://localhost:3000/login` in your browser. *(Make sure the FastAPI backend server is active on port `8000` for live authentication requests).*