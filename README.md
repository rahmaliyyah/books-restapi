# Books REST API

Book Management REST API built with Laravel & MySQL. Features full CRUD operations across 5 endpoints using API Resource Controllers and Eloquent ORM. Built as an assignment for the Advanced Web Application Development course.

---

## Tech Stack

- **Framework:** Laravel
- **Database:** MySQL
- **Tools:** Postman (API Testing)

---

## Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/YOUR_USERNAME/books-restapi.git
   cd books-restapi
   ```

2. **Install dependencies**
   ```bash
   composer install
   ```

3. **Copy `.env` file**
   ```bash
   cp .env.example .env
   ```

4. **Configure database** in `.env`
   ```env
   DB_CONNECTION=mysql
   DB_HOST=127.0.0.1
   DB_PORT=3306
   DB_DATABASE=books_restapi
   DB_USERNAME=root
   DB_PASSWORD=
   ```

5. **Generate app key**
   ```bash
   php artisan key:generate
   ```

6. **Run migration**
   ```bash
   php artisan migrate
   ```

7. **Start the server**
   ```bash
   php artisan serve
   ```

---

## Book Table and Attribute

| Field       | Type    | Description          |
|-------------|---------|----------------------|
| `id`        | integer | Auto-increment       |
| `title`     | string  | Title of the book    |
| `author`    | string  | Author of the book   |
| `publisher` | string  | Publisher name       |
| `year`      | year    | Publication year     |

---

## API Endpoints

Base URL: `http://127.0.0.1:8000`

| Method   | Endpoint           | Description        |
|----------|--------------------|--------------------|
| `GET`    | `/api/books`       | Get all books      |
| `POST`   | `/api/books`       | Add a new book     |
| `GET`    | `/api/books/{id}`  | Get book by ID     |
| `PUT`    | `/api/books/{id}`  | Update book by ID  |
| `DELETE` | `/api/books/{id}`  | Delete book by ID  |

---

## Endpoint Usage

### 1. GET `/api/books` — Get All Books

Retrieve a list of all books.

**Request:**
```
GET http://127.0.0.1:8000/api/books
```

**Response `200 OK`:**
```json
[
    {
        "id": 1,
        "title": "Penance",
        "author": "Kanae Minato",
        "publisher": "Gramedia",
        "year": 2026,
        "created_at": "2026-03-15T00:00:00.000000Z",
        "updated_at": "2026-03-15T00:00:00.000000Z"
    }
]
```

---

### 2. POST `/api/books` — Add a New Book

Create a new book record.

**Request:**
```
POST http://127.0.0.1:8000/api/books
Content-Type: application/json
```

**Request Body:**
```json
{
    "title": "Absolute Justice",
    "author": "Akiyoshi Rikako",
    "publisher": "Gramedia",
    "year": 2024
}
```

**Response `201 Created`:**
```json
{
    "id": 2,
    "title": "Absolute Justice",
    "author": "Akiyoshi Rikako",
    "publisher": "Gramedia",
    "year": 2024,
    "created_at": "2026-03-15T00:00:00.000000Z",
    "updated_at": "2026-03-15T00:00:00.000000Z"
}
```

---

### 3. GET `/api/books/{id}` — Get Book by ID

Retrieve a single book by its ID.

**Request:**
```
GET http://127.0.0.1:8000/api/books/1
```

**Response `200 OK`:**
```json
{
      "id": 1,
        "title": "Penance",
        "author": "Kanae Minato",
        "publisher": "Gramedia",
        "year": 2026,
        "created_at": "2026-03-15T00:00:00.000000Z",
        "updated_at": "2026-03-15T00:00:00.000000Z"
}
```

**Response `404 Not Found`:**
```json
{
    "message": "Book not found"
}
```

---

### 4. PUT `/api/books/{id}` — Update Book by ID

Update an existing book record.

**Request:**
```
PUT http://127.0.0.1:8000/api/books/1
Content-Type: application/json
```

**Request Body:**
```json
{
    "title": "Holy Mother",
    "author": "Akiyoshi Rikako",
    "publisher": "Gramedia",
    "year": 2025
}
```

**Response `200 OK`:**
```json
{
    "id": 1,
    "title": "Holy Mother",
    "author": "",
    "publisher": "Gramedia",
    "year": 2025,
    "created_at": "2026-03-15T00:00:00.000000Z",
    "updated_at": "2026-03-15T00:00:00.000000Z"
}
```

**Response `404 Not Found`:**
```json
{
    "message": "Book not found"
}
```

---

### 5. DELETE `/api/books/{id}` — Delete Book by ID

Delete a book record by its ID.

**Request:**
```
DELETE http://127.0.0.1:8000/api/books/1
```

**Response `200 OK`:**
```json
{
    "message": "Book deleted successfully"
}
```

**Response `404 Not Found`:**
```json
{
    "message": "Book not found"
}
```

---

