# 🚀 REST_CLASS - RESTful CRUD Application

A simple and interactive **RESTful CRUD (Create, Read, Update, Delete)** web application built using **Node.js**, **Express.js**, **EJS**, **Method Override**, and **UUID**.

This project demonstrates how REST architecture works by allowing users to create, view, update, and delete posts through a clean web interface.

---

## 📖 About the Project

This application mimics a simple social posting platform where users can:

- Create a new post
- View all posts
- View post details
- Edit existing posts
- Delete posts

All CRUD operations follow REST principles using Express.js routes.

---

## ✨ Features

- 📝 Create Posts
- 📋 View All Posts
- 🔍 View Individual Post Details
- ✏️ Edit Existing Posts
- 🗑️ Delete Posts
- 🔄 RESTful Routing
- 🆔 Unique IDs using UUID
- 📱 Clean and Simple User Interface

---

## 🛠️ Technologies Used

- Node.js
- Express.js
- EJS
- HTML5
- CSS3
- JavaScript
- UUID
- Method Override
- Nodemon

---

## 📂 Project Structure

```text
REST_CLASS/
│
├── public/
│
├── screenshots/
│   ├── home-page.png
│   ├── post-details.png
│   ├── edit-post.png
│   └── delete-post.png
│
├── views/
│   ├── index.ejs
│   ├── new.ejs
│   ├── show.ejs
│   └── edit.ejs
│
├── index.js
├── package.json
├── package-lock.json
├── .gitignore
└── README.md
```

---

# 📸 Application Screenshots

## 🏠 Home Page

Displays all posts with options to view, edit, or delete.

![Home Page](screenshots/home-page.png)

---

## 📄 Post Details

Displays complete information about a selected post.

![Post Details](screenshots/post-details.png)

---

## ✏️ Edit Post

Allows users to edit the content of an existing post.

![Edit Post](screenshots/edit-post.png)

---

## 🗑️ Delete Post

Users can remove any post from the application.

![Delete Post](screenshots/delete-post.png)

---

# ⚙️ Installation

## Clone the repository

```bash
git clone https://github.com/ViratPandey-del/REST_CLASS.git
```

---

## Navigate to project folder

```bash
cd REST_CLASS
```

---

## Install dependencies

```bash
npm install
```

---

## Run the application

Development Mode

```bash
npm run dev
```

Production Mode

```bash
npm start
```

---

## Open in Browser

Visit

```
http://localhost:8080/posts
```

---

# 📚 REST API Routes

| Method | Route | Description |
|---------|-------|-------------|
| GET | `/posts` | Display all posts |
| GET | `/posts/new` | Open Create Post page |
| POST | `/posts` | Create a new post |
| GET | `/posts/:id` | View post details |
| GET | `/posts/:id/edit` | Open Edit page |
| PATCH | `/posts/:id` | Update a post |
| DELETE | `/posts/:id` | Delete a post |

---

# 📖 What I Learned

Through this project I gained hands-on experience with:

- Express.js Routing
- RESTful APIs
- CRUD Operations
- Dynamic Routing
- Route Parameters
- EJS Templating
- Method Override
- UUID Package
- Express Middleware
- Handling Forms
- Organizing Node.js Projects

---

# 🚀 Future Improvements

- 💾 Store posts in MongoDB
- 🔐 User Authentication
- ❤️ Like & Comment System
- 📱 Responsive UI
- 🌙 Dark Mode
- 📷 Image Upload
- 🔎 Search Functionality
- 📄 Pagination
- 👤 User Profiles

---

# 👨‍💻 Author

**Virat Pandey**

GitHub:
https://github.com/ViratPandey-del

---

# ⭐ Show Your Support

If you like this project, consider giving it a ⭐ on GitHub.

It motivates me to keep learning and building more projects.

---

# 📄 License

This project is licensed under the **MIT License**.