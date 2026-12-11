# Movie REST API

A REST API built with **Node.js**, **Express**, and **Firebase Firestore** for managing movie records. It supports full CRUD operations and is protected with **Firebase Authentication** (Bearer ID token).

**Course:** SIA101 – System Integration and Architecture
**Author:** _Your Full Name_

---

## Tech Stack

- Node.js
- Express
- Firebase Admin SDK (Cloud Firestore)
- Firebase Authentication (Email/Password)
- dotenv
- Postman (testing)

---

## Project Structure

```
RESURRECCION_MOVIE_API/
├── configuration/
│   └── firebaseConfig.js
├── controllers/
│   └── movieController.js
├── middleware/
│   └── auth.js
├── routes/
│   ├── authRoutes.js
│   └── movieRoutes.js
├── credentials/            (ignored by Git)
│   └── serviceAccountKey.json
├── .env                    (ignored by Git)
├── .env.example
├── .gitignore
├── package.json
└── server.js
```

---

## Setup

### 1. Clone and install

```bash
git clone <your-repository-url>
cd RESURRECCION_MOVIE_API
npm install
```

### 2. Firebase service account key

1. Open the [Firebase Console](https://console.firebase.google.com/) and select your project.
2. Go to **Project settings → Service accounts**.
3. Click **Generate new private key**.
4. Save the file as `credentials/serviceAccountKey.json`.

> **Never commit this file.** It gives privileged access to your Firebase project.

### 3. Enable Firebase Authentication

1. Firebase Console → **Authentication → Get started**.
2. **Sign-in method** → enable **Email/Password**.
3. **Users** → **Add user** (example: `admin@test.com` / `admin123`).

### 4. Environment variables

Create a `.env` file in the project root (see `.env.example`):

```
FIREBASE_API_KEY=your-firebase-web-api-key
```

The Web API key is found in **Project settings → General → Your apps → SDK setup and configuration** (`apiKey`).

### 5. Firestore database

Create a Firestore database and a collection named `movies`. Documents use this structure:

| Field | Type | Description |
|---|---|---|
| `title` | string | Movie title |
| `releaseDate` | number | Year of release |
| `gotOscar` | boolean | Whether the movie won an Oscar |
| `userId` | string | ID of the user associated with the record |

The **document ID** is custom (for example `abc123`) and is supplied by the client when creating a movie.

### 6. Run the server

```bash
node server.js
```

The server runs at `http://localhost:3000`.

---

## Authentication

All `/api/movies` endpoints require a **Firebase ID token** sent as a Bearer token.

### Login

`POST /api/auth/login`

**Request body**

```json
{
  "email": "admin@test.com",
  "password": "admin123"
}
```

**Response `200 OK`**

```json
{
  "token": "eyJhbGciOiJSUzI1NiIsImtpZCI6..."
}
```

**Response `400 Bad Request`**

```json
{
  "message": "email and password are required"
}
```

**Response `401 Unauthorized`**

```json
{
  "message": "Invalid credentials"
}
```

The token expires after **1 hour**. Log in again to get a new one.

### Using the token

Send the token in the `Authorization` header of every protected request:

```
Authorization: Bearer <your-token>
```

In Postman: **Authorization** tab → Type **Bearer Token** → paste the token (or use `{{token}}`).

### Token scenarios

| Scenario | Result |
|---|---|
| Valid token | `200 OK` (request proceeds) |
| Invalid or expired token | `401` `{"message": "Invalid or expired token"}` |
| Missing token | `401` `{"message": "Missing or invalid Authorization header"}` |

---

## Endpoints

| Method | Endpoint | Auth | Description |
|---|---|---|---|
| POST | `/api/auth/login` | No | Get a Bearer token |
| GET | `/api/movies` | Yes | Retrieve all movies |
| GET | `/api/movies/:id` | Yes | Retrieve one movie |
| POST | `/api/movies` | Yes | Add a new movie |
| PUT | `/api/movies/:id` | Yes | Replace an entire movie record |
| PATCH | `/api/movies/:id` | Yes | Partially update a movie |
| DELETE | `/api/movies/:id` | Yes | Delete a movie |

---

### GET `/api/movies`

Returns all movies.

**Response `200 OK`**

```json
[
  {
    "id": "abc123",
    "title": "Interstellar",
    "releaseDate": 2014,
    "gotOscar": true,
    "userId": "user123"
  },
  {
    "id": "jkl123",
    "title": "The Dark Knight",
    "releaseDate": 2008,
    "gotOscar": false,
    "userId": "user123"
  }
]
```

If the collection is empty, the response is `[]`.

---

### GET `/api/movies/:id`

Returns a single movie by its document ID.

**Example:** `GET /api/movies/abc123`

**Response `200 OK`**

```json
{
  "id": "abc123",
  "title": "Interstellar",
  "releaseDate": 2014,
  "gotOscar": true,
  "userId": "user123"
}
```

**Response `404 Not Found`**

```json
{
  "message": "Movie not found"
}
```

---

### POST `/api/movies`

Creates a new movie with a custom document ID.

**Request body**

```json
{
  "id": "mno123",
  "title": "Inception",
  "releaseDate": 2010,
  "gotOscar": true,
  "userId": "user123"
}
```

| Field | Type | Required | Notes |
|---|---|---|---|
| `id` | string | Yes | Must not contain `/` and must be unique |
| `title` | string | Yes | Non-empty |
| `releaseDate` | number | Yes | Year |
| `gotOscar` | boolean | Yes | `true` or `false` |
| `userId` | string | Yes | Non-empty |

**Response `201 Created`**

```json
{
  "id": "mno123",
  "title": "Inception",
  "releaseDate": 2010,
  "gotOscar": true,
  "userId": "user123"
}
```

**Response `400 Bad Request`**

```json
{
  "message": "title (string), releaseDate (number), gotOscar (boolean), and userId (string) are required"
}
```

**Response `409 Conflict`**

```json
{
  "message": "ID already exists"
}
```

---

### PUT `/api/movies/:id`

Replaces the **entire** movie record. All four fields are required. The ID comes from the URL, not the body.

**Example:** `PUT /api/movies/mno123`

**Request body**

```json
{
  "title": "The Dark Knight Rises",
  "releaseDate": 2012,
  "gotOscar": false,
  "userId": "user123"
}
```

**Response `200 OK`**

```json
{
  "id": "mno123",
  "title": "The Dark Knight Rises",
  "releaseDate": 2012,
  "gotOscar": false,
  "userId": "user123"
}
```

**Response `400 Bad Request`** – a field is missing or has the wrong type.

**Response `404 Not Found`**

```json
{
  "message": "Movie not found"
}
```

---

### PATCH `/api/movies/:id`

Updates one or more fields without changing the rest.

**Example:** `PATCH /api/movies/mno123`

**Request body**

```json
{
  "gotOscar": true
}
```

**Response `200 OK`**

```json
{
  "id": "mno123",
  "title": "The Dark Knight Rises",
  "releaseDate": 2012,
  "gotOscar": true,
  "userId": "user123"
}
```

**Response `400 Bad Request`**

```json
{
  "message": "No valid fields to update"
}
```

**Response `404 Not Found`**

```json
{
  "message": "Movie not found"
}
```

---

### DELETE `/api/movies/:id`

Deletes a movie.

**Example:** `DELETE /api/movies/mno123`

**Response `200 OK`**

```json
{
  "message": "Movie deleted successfully",
  "id": "mno123"
}
```

**Response `404 Not Found`**

```json
{
  "message": "Movie not found"
}
```

After deleting, send `GET /api/movies/mno123` to verify. It should return `404 Movie not found`.

---

## PUT vs PATCH vs POST

| | POST | PUT | PATCH |
|---|---|---|---|
| Purpose | Create a new record | Replace an existing record | Update some fields |
| URL | `/api/movies` | `/api/movies/:id` | `/api/movies/:id` |
| `id` location | Request body | URL | URL |
| Fields required | All | All | At least one |
| If ID already exists | `409` | `200` | `200` |
| If ID does not exist | `201` | `404` | `404` |

---

## Status Codes

| Code | Meaning |
|---|---|
| 200 | OK |
| 201 | Created |
| 400 | Bad request (missing or invalid data) |
| 401 | Unauthorized (missing, invalid, or expired token) |
| 404 | Not found |
| 409 | Conflict (ID already exists) |
| 500 | Internal server error |

---

## Testing with Postman

1. `POST /api/auth/login` with email and password, then copy the `token`.
2. For each movie request, set **Authorization → Bearer Token** and paste the token (or use `{{token}}`).
3. Test the three token scenarios: valid, invalid (edit the token), and missing (No Auth).
4. Test GET, POST, PUT, PATCH, and DELETE, then verify the result with GET.

---

## Security Notes

- `credentials/`, `.env`, and `node_modules/` are listed in `.gitignore`.
- Never commit the Firebase service account key.
- If a key is ever exposed, delete it in Google Cloud Console and generate a new one.

---

## License

For academic use.
