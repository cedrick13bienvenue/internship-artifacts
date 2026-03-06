# MEAN Stack Implementation on AWS

## Project Overview

This project involves deploying a **MEAN Stack** (MongoDB, Express, Angular, Node.js) web application on an AWS EC2 instance. The system manages a book register, allowing users to perform CRUD operations through an Angular frontend and a Node.js/Express backend.

---

## Phase 0: Provisioning the AWS EC2 Instance

Before installing software, you must provision the virtual hardware.

### 0.1 Launching the Instance

1. **AMI**: Choose **Ubuntu Server 24.04 LTS**.
2. **Instance Type**: Select `t2.micro` (Free Tier eligible).
3. **Key Pair**: Create or select a `.pem` file to allow SSH access.

### 0.2 Network Configuration (Security Groups)

Modify the **Inbound Rules** of your Security Group to allow traffic on the following ports:

| Protocol | Port Range | Source | Purpose |
| --- | --- | --- | --- |
| **SSH** | 22 | `0.0.0.0/0` | Remote Terminal Access |
| **Custom TCP** | 3300 | `0.0.0.0/0` | MEAN Web Application |

> **Expected Output**: The EC2 dashboard should show your instance as "Running".
> ![Instance provisioning](screenshoots/1.png)

---

## Phase 1: Environment & Database Setup

### 1.1 Install Node.js

Node.js executes the backend JavaScript code.

```bash
sudo apt update && sudo apt upgrade -y
sudo apt -y install curl dirmngr apt-transport-https lsb-release ca-certificates
curl -sL https://deb.nodesource.com/setup_18.x | sudo -E bash -
sudo apt install -y nodejs

```

> **Expected Output**: `node -v` displays v18.x or higher.
> ![Installation](screenshoots/2.png)

### 1.2 Install MongoDB 7.0

Install the database locally on the EC2 instance.

```bash
sudo apt-get install -y gnupg curl
curl -fsSL https://www.mongodb.org/static/pgp/server-7.0.asc | sudo gpg -o /usr/share/keyrings/mongodb-server-7.0.gpg --dearmor
echo "deb [ arch=amd64,arm64 signed-by=/usr/share/keyrings/mongodb-server-7.0.gpg ] https://repo.mongodb.org/apt/ubuntu jammy/mongodb-org/7.0 multiverse" | sudo tee /etc/apt/sources.list.d/mongodb-org-7.0.list
sudo apt-get update
sudo apt-get install -y mongodb-org
sudo systemctl start mongod

```

> **Expected Output**: `sudo systemctl status mongod` shows "active (running)".
> ![mongodb](screenshoots/3.png)

---

## Phase 2: Backend Structure

### 2.1 Initialize Project

```bash
mkdir Books && cd Books
npm init -y
npm install express mongoose body-parser
mkdir -p apps/models

```

### 2.2 Data Model (`apps/models/book.js`)

```javascript
const mongoose = require('mongoose');
const bookSchema = new mongoose.Schema({
  name: { type: String, required: true },
  isbn: { type: String, required: true, unique: true, index: true },
  author: { type: String, required: true },
  pages: { type: Number, required: true, min: 1 }
}, { timestamps: true });
module.exports = mongoose.model('Book', bookSchema);

```

### 2.3 API Routes (`apps/routes.js`)

```javascript
const Book = require('./models/book');
module.exports = function(app) {
  app.get('/book', async (req, res) => {
    const books = await Book.find();
    res.json(books);
  });
  app.post('/book', async (req, res) => {
    const book = new Book(req.body);
    await book.save();
    res.status(201).json({ message: 'Successfully added book', book });
  });
  app.delete('/book/:isbn', async (req, res) => {
    await Book.findOneAndDelete({ isbn: req.params.isbn });
    res.json({ message: "Book deleted" });
  });
};

```

---

## Phase 3: Frontend Development (AngularJS)

### 3.1 Controller (`public/script.js`)

```javascript
angular.module('myApp', [])
.controller('myCtrl', function($scope, $http) {
  const fetch = () => $http.get('/book').then(res => $scope.books = res.data);
  fetch();
  $scope.add_book = () => {
    const data = { name: $scope.Name, isbn: $scope.Isbn, author: $scope.Author, pages: $scope.Pages };
    $http.post('/book', data).then(() => { 
        fetch(); 
        $scope.Name = $scope.Isbn = $scope.Author = $scope.Pages = ""; 
    });
  };
  $scope.del_book = (book) => $http.delete(`/book/${book.isbn}`).then(() => fetch());
});

```

### 3.2 View (`public/index.html`)

The interface for managing the book register.

---

## Phase 4: Server Execution

### 4.1 Entry Point (`server.js`)

```javascript
const express = require('express');
const mongoose = require('mongoose');
const path = require('path');
const app = express();
const PORT = 3300;

mongoose.connect('mongodb://localhost:27017/test');
app.use(express.static(path.join(__dirname, 'public')));
app.use(express.json());
require('./apps/routes')(app);

app.listen(PORT, () => console.log(`Server up: http://localhost:${PORT}`));

```

### 4.2 Final Launch

```bash
node server.js

```

> **Final Verification**: Access the app at `http://<Public-IP>:3300`.
> ![launch](screenshoots/4.png)