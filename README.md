# Blog Application

## Description
A full-stack Blog Application built with the MEVN stack (MongoDB, Express, Vue.js, Node.js). Users can register, log in, create blog posts, and leave comments. Admins can delete any post or comment.

## Features
- User registration and login with JWT authentication
- Password hashing with bcrypt
- Create, read, update, and delete blog posts
- Only the post author can edit or delete their own posts
- All users (even guests) can view posts and comments
- Logged-in users can comment on any post
- Admin can delete any post or comment

## Tech Stack
- **Backend:** Node.js, Express, MongoDB, Mongoose, JWT, bcrypt
- **Frontend:** Vue 3, Vite, Pinia, Vue Router, Axios, Bootstrap 5

## Project Structure
```
s87-s89/
├── server/        ← Backend API
└── client/        ← Vue.js Frontend
```

## How to Run

### Server
```bash
cd server
npm install
# Create a .env file based on .env.sample and fill in your values
node index.js
```

### Client
```bash
cd client
npm install
npm run dev
```

Open your browser at: http://localhost:5173

## API Endpoints

| Method | Route | Access | Description |
|--------|-------|--------|-------------|
| POST | /users/register | Public | Register a new user |
| POST | /users/login | Public | Login and get token |
| GET | /users/details | Logged in | Get own profile |
| GET | /posts | Public | Get all posts |
| GET | /posts/:id | Public | Get one post |
| POST | /posts | Logged in | Create a post |
| PATCH | /posts/:id | Author only | Edit a post |
| DELETE | /posts/:id | Author or Admin | Delete a post |
| GET | /comments/:postId | Public | Get comments for a post |
| POST | /comments/:postId | Logged in | Add a comment |
| DELETE | /comments/:id | Admin only | Delete a comment |

## Test Credentials
Create a test admin account by registering normally, then manually setting `isAdmin: true` in MongoDB Atlas.
