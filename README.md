# 🚀 PHP REST API

A simple RESTful API built with **PHP** and **MySQL** that performs CRUD (Create, Read, Update, Delete) operations. This project demonstrates how to build a REST API using core PHP without any framework.

---

## ✨ Features

- 📋 Get all records
- 🔍 Get a single record by ID
- ➕ Create a new record
- ✏️ Update existing data
- ❌ Delete data
- 📦 JSON Request & Response
- 🌐 RESTful API
- 🛢 MySQL Database

---

## 🛠 Technologies

- PHP
- MySQL
- XAMPP / LAMP
- REST API
- JSON

---

## 📂 Project Structure

```
PHP_API/
│
├── api.php
├── function.php
├── dbcon.php
├── .htaccess
├── database.sql
└── README.md
```

> Folder names may vary depending on your project structure.

---

## ⚙️ Installation

### 1. Clone Repository

```bash
git clone https://github.com/Zackik/PHP_API.git
```

### 2. Move Project

For XAMPP:

```
xampp/htdocs/PHP_API
```

For Linux (LAMP):

```
/opt/lampp/htdocs/PHP_API
```

### 3. Create Database

Import

```
database.sql
```

into phpMyAdmin.

---

## 🔧 Configure Database

Open

```
dbcon.php
```

Update your database credentials.

```php
$host = "localhost";
$username = "root";
$password = "";
$database = "your_database";
```

---

## ▶️ Run Project

Start:

- Apache
- MySQL

Then visit:

```
http://localhost/PHP_API/
```

---

# 📌 API Endpoints

## Get All

```
GET /api.php
```

Response

```json
{
    "status":200,
    "data":[]
}
```

---

## Get By ID

```
GET /api.php?id=1
```

---

## Create

```
POST /api.php
```

Request

```json
{
    "name":"John",
    "email":"john@gmail.com",
    "phone":"0123456789"
}
```

---

## Update

```
PUT /api.php
```

Request

```json
{
    "id":1,
    "name":"John Updated",
    "email":"john@gmail.com",
    "phone":"099999999"
}
```

---

## Delete

```
DELETE /api.php
```

Request

```json
{
    "id":1
}
```

---

# 🧪 Testing

You can test the API using:

- Postman
- Insomnia
- Thunder Client (VS Code)

---

# 📸 Screenshots

Example:

```
README/
│── postman_get.png
│── postman_post.png
│── postman_put.png
└── postman_delete.png
```

Then display images like:

```md
## GET

![GET](README/postman_get.png)

## POST

![POST](README/postman_post.png)

## PUT

![PUT](README/postman_put.png)

## DELETE

![DELETE](README/postman_delete.png)
```

---

# 📖 HTTP Status Codes

| Code | Description |
|------|-------------|
|200|Success|
|201|Created|
|400|Bad Request|
|404|Not Found|
|405|Method Not Allowed|
|500|Internal Server Error|

---

# 📜 License

This project is licensed under the MIT License.

---

# 👨‍💻 Author

**Thanh Bui**

GitHub: https://github.com/Zackik

---

⭐ If you found this project useful, please give it a star on GitHub.
