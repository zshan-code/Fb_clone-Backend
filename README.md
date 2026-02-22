# Facebook Clone - Backend

A robust and scalable Node.js/Express backend for a Facebook-style social media platform.

## 🚀 Features

- **User Authentication**: Secure login and signup with JWT and Google OAuth2.0.
- **Database**: Efficient data management with MongoDB and Mongoose.
- **File Uploads**: Cloud-integrated media storage via Cloudinary and Multer.
- **Real-time**: WebSocket integration with Socket.io for messaging and notifications.
- **Security**: Password hashing with Bcryptjs and cookie-based sessions.

## 🛠️ Tech Stack

- **Runtime**: Node.js
- **Framework**: Express.js
- **Database**: MongoDB (Mongoose ODM)
- **Authentication**: Passport.js (Google Strategy) & JWT
- **Storage**: Cloudinary
- **Real-time**: Socket.io

## 🏁 Getting Started

### Prerequisites

- Node.js
- MongoDB account/URI
- Cloudinary account credentials

### Installation

1. Navigate to the backend directory:
   ```bash
   cd backend
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Configure environment variables:
   Create a `.env` file based on your credentials (PORT, MONGO_URI, JWT_SECRET, etc.).

4. Start the server:
   ```bash
   # For development (with nodemon)
   npm run dev

   # For production
   npm start
   ```

Frontend repo link: https://github.com/zshan-code/Fb_clone-Frontend.git
## 📜 API Overview

The backend provides several endpoints for:
- User management (Auth, Profiles)
- Post management (Create, Read, Update, Delete)
- Social interactions (Friends, Likes, Comments)
- Media handling (Uploads)
