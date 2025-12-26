# Recipes CRUD API 🍽️

A simple and complete CRUD (Create, Read, Update, Delete) REST API for managing recipes, built using **Node.js**, **Express.js**, **MongoDB**, and **Mongoose**, following the **MVC architecture**.

---

## 📌 Features

- Create a new recipe
- Retrieve all recipes
- Retrieve a single recipe by ID
- Update a recipe by ID
- Delete a recipe by ID
- Proper error handling and validation
- MVC folder structure
- Postman API documentation
- MongoDB integration using Mongoose

---

## 🛠️ Tech Stack

- **Node.js**
- **Express.js**
- **MongoDB (Mongoose)**
- **Postman**
- **Render (Deployment)**

---

## 📂 Project Structure (MVC)

recipes-app/
│
├── controllers/
│ └── recipeController.js
│
├── models/
│ └── Recipe.js
│
├── routes/
│ └── recipeRoutes.js
│
├── config/
│ └── db.js
│
├── app.js
├── server.js
├── .env
├── package.json
└── README.md

| Method | Endpoint           | Description         |
| ------ | ------------------ | ------------------- |
| POST   | `/api/recipes`     | Create a new recipe |
| GET    | `/api/recipes`     | Get all recipes     |
| GET    | `/api/recipes/:id` | Get recipe by ID    |
| PUT    | `/api/recipes/:id` | Update recipe by ID |
| DELETE | `/api/recipes/:id` | Delete recipe by ID |
