# MongoDB User Management App

This is a simple user management web application built with **Node.js**, **Express**, **MongoDB (Mongoose)**, and **EJS**. It allows you to create, read, update, and delete (CRUD) user records, each with a name, email, and image URL.

## Features

- Add new users with name, email, and image URL
- View all users in a styled list
- Edit user details
- Delete users
- Responsive UI using Tailwind CSS and custom styles

## Prerequisites

- [Node.js](https://nodejs.org/) installed
- [MongoDB](https://www.mongodb.com/) running locally on default port (`mongodb://127.0.0.1:27017`)
- (Optional) [Git](https://git-scm.com/) for cloning the repository

## Installation

1. **Clone the repository** (or download the source code):

   ```sh
   git clone <repository-url>
   cd mongoDB
   ```

2. **Install dependencies:**

   ```sh
   npm install
   ```

3. **Start MongoDB** (if not already running):

   ```sh
   mongod
   ```

4. **Run the application:**

   ```sh
   node app.js
   ```

5. **Open your browser and visit:**

   ```
   http://localhost:3000
   ```

## Project Structure

```
app.js
model/
  user.js
public/
  images/
  javascript/
  stylesheet/
    style.css
views/
  edit.ejs
  index.ejs
  read.ejs
```

- `app.js`: Main server file with all routes and logic
- `model/user.js`: Mongoose schema and model for users
- `views/`: EJS templates for rendering pages
- `public/`: Static assets (CSS, images, JS)

## Usage

- **Create User:** Fill the form on the home page and submit.
- **View Users:** Click "All users" or go to `/read`.
- **Edit User:** Click "Edit" on a user card.
- **Delete User:** Click "Delete" on a user card.

## License

This project is licensed under the ISC License.

---

*Made with Node.js, Express, MongoDB, and EJS.*