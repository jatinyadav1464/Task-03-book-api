
# 📚 Book API

A simple REST API built with **Express.js** to manage a collection of books.  
Supports **GET, POST, PUT, DELETE** operations.

---

## **Table of Contents**
1. [Features](#features)
2. [Endpoints](#endpoints)
3. [How to Run Locally](#how-to-run-locally)
4. [Folder Structure](#folder-structure)
5. [Screenshots](#screenshots)

---

## **Features**
- Store book objects with **id, title, and author**.
- Retrieve all books.
- Add new books.
- Update existing books by ID.
- Delete books by ID.

---

## **Endpoints**

### 1️⃣ GET /books
- Returns all books.
- **Method:** GET  
- **URL:** `http://localhost:3000/books`  

**Example Response:**
```json
[
  { "id": 1, "title": "The Great Gatsby", "author": "F. Scott Fitzgerald" },
  { "id": 2, "title": "To Kill a Mockingbird", "author": "Harper Lee" },
  { "id": 3, "title": "1984", "author": "George Orwell" }
]
````

**Screenshot:**
![GET Books](screenshots/get_books.png)

---

### 2️⃣ POST /books

* Adds a new book.
* **Method:** POST
* **URL:** `http://localhost:3000/books`
* **Body (JSON):**

```json
{
  "title": "Harry Potter",
  "author": "J.K. Rowling"
}
```

**Screenshot:**
![POST Books](screenshots/post_books.png)

---

### 3️⃣ PUT /books/:id

* Updates a book by its ID.
* **Method:** PUT
* **URL:** `http://localhost:3000/books/1`
* **Body (JSON):**

```json
{
  "title": "The Great Gatsby Updated",
  "author": "F. Scott Fitzgerald"
}
```

**Screenshot:**
![PUT Books](screenshots/put_books.png)

---

### 4️⃣ DELETE /books/:id

* Deletes a book by ID.
* **Method:** DELETE
* **URL:** `http://localhost:3000/books/2`
  **Screenshot:**
  ![DELETE Books](screenshots/delete_books.png)

---

## **How to Run Locally**

1. Clone the repository:

```bash
git clone https://github.com/jatinyadav1464/Task-03-book-api.git
```

2. Navigate to the project folder:

```bash
cd books-api
```

3. Install dependencies:

```bash
npm install
```

4. Start the server:

```bash
npm start
```

5. Test endpoints using **Postman** at `http://localhost:3000`.

---

## **Folder Structure**

```
book-api/
│
├─ server.js          # Main server file
├─ package.json       # Node dependencies & scripts
├─ README.md          # Project documentation
└─ screenshots/       # Postman screenshots (GET, POST, PUT, DELETE)
```

---

## **Notes**

* Make sure to send **JSON** in POST and PUT requests.
* Use a tool like **Postman** or **Insomnia** to test API endpoints.
* Server runs on **port 3000** by default (`http://localhost:3000`).

**## Author**

* Developed by Jatin Yadav
