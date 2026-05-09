# Quora REST API

A simple RESTful CRUD application built using Node.js, Express.js, EJS, and method-override.

---

## Features

- View all posts
- Create new posts
- Edit existing posts
- Delete posts
- REST API routing
- Dynamic EJS templates

---

## Technologies Used

- Node.js
- Express.js
- EJS
- UUID
- Method-Override
- CSS

---

## Packages Used

Install all required packages using:

```bash
npm install
```

Or install manually:

```bash
npm install express ejs uuid method-override
```

---

## Run the Project

Start the server using:

```bash
node index.js
```

Server will run on:

```bash
http://localhost:8080/posts
```

---

## Project Structure

```text
project/
│
├── views/
├── public/
├── index.js
├── package.json
└── README.md
```

---

## REST Routes

| Method | Route | Description |
|---|---|---|
| GET | /posts | Show all posts |
| GET | /posts/new | Form to create post |
| POST | /posts | Create new post |
| GET | /posts/:id | Show single post |
| GET | /posts/:id/edit | Edit form |
| PATCH | /posts/:id | Update post |
| DELETE | /posts/:id | Delete post |

---

## Author

Developed by Deekshay
