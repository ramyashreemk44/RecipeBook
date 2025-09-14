# RecipeBook

Authenticated recipe management with a built-in shopping list.

## 📌 Overview

RecipeBook lets users sign up or log in, then browse, add, and edit recipes while maintaining a shopping list of ingredients. Authentication state persists across page reloads, and data can be saved/fetched from a protected backend.

## ✨ Features

* Email/password authentication (login & signup) with persisted session
* Guarded navigation for recipe routes
* Recipes: create, select, and edit (title, description, image)
* Shopping List: add, edit, and delete ingredients
* Save and fetch data via HttpClient
* Clean and responsive UI

## 🛠 Tech Stack

* **Frontend**: Angular
* **Routing**: Angular Router
* **HTTP**: HttpClient
* **Styling**: CSS / SCSS
* **Package Manager**: npm

## 🚀 Getting Started

### Prerequisites

Make sure you have Node.js and Angular CLI installed:

```bash
node -v
npm -v
ng version
Installation
Clone the repo and install dependencies:

bash
Copy code
git clone https://github.com/ramyashreemk44/RecipeBook.git
cd RecipeBook
npm install
Running the App
bash
Copy code
ng serve
Then open http://localhost:4200 in your browser.
```

## 📸 Screenshots

![Auth](assets/screenshots/Auth.png)
![Login Failed](assets/screenshots/Login%20Failed.png)
![Login Filled](assets/screenshots/Login%20Filled.png)
![Empty Recipes Page](assets/screenshots/Empty%20Recipes%20Page.png)
![Recipes](assets/screenshots/Recipes.png)
![Shopping List](assets/screenshots/Shopping%20List.png)

## 📈 Future Enhancements
Image upload and rich recipe editor

Pagination and search for recipes

Role-based access (admin/editor)

Persist shopping list per user
