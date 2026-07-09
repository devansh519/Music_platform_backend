# Music Platform API

A Node.js and Express backend for a music platform with user authentication, artist-only music uploads, album creation, and MongoDB persistence.

## Features

- Register, login, and logout with JWT stored in cookies
- Role-based access for users and artists
- Upload music files to ImageKit
- Create albums from uploaded music
- Fetch music and album data from MongoDB

## Tech Stack

- Node.js
- Express
- MongoDB and Mongoose
- JWT authentication
- bcryptjs password hashing
- Multer file upload handling
- ImageKit storage

## Getting Started

Install dependencies:

```bash
npm install
```

Create a local `.env` file from the example:

```bash
cp .env.example .env
```

Fill in the required environment variables:

```env
MONGO_URI=
JWT_SECRET=
IMAGEKIT_PRIVATE_KEY=
```

Start the development server:

```bash
npm run dev
```

Start the server without nodemon:

```bash
npm start
```

The API runs on:

```text
http://localhost:3000
```

## API Routes

### Auth

| Method | Route | Description |
| --- | --- | --- |
| POST | `/api/auth/register` | Register a new user or artist |
| POST | `/api/auth/login` | Login and set the auth cookie |
| POST | `/api/auth/logout` | Clear the auth cookie |

Register body:

```json
{
  "username": "artist1",
  "email": "artist@example.com",
  "password": "password123",
  "role": "artist"
}
```

Login body:

```json
{
  "email": "artist@example.com",
  "password": "password123"
}
```

Roles should be lowercase:

```text
user
artist
```

### Music

| Method | Route | Access | Description |
| --- | --- | --- | --- |
| POST | `/api/music/upload` | Artist | Upload a music file |
| POST | `/api/music/album` | Artist | Create an album |
| GET | `/api/music` | User | Get all music |
| GET | `/api/music/albums` | User | Get all albums |
| GET | `/api/music/albums/:albumId` | User | Get an album by ID |

Upload music as `multipart/form-data`:

| Field | Type | Description |
| --- | --- | --- |
| `title` | text | Music title |
| `music` | file | Audio file to upload |

Create album body:

```json
{
  "title": "My First Album",
  "musicIds": ["music_id_1", "music_id_2"]
}
```

## Project Structure

```text
.
├── server.js
├── src
│   ├── app.js
│   ├── controller
│   ├── db
│   ├── middlewares
│   ├── models
│   ├── routes
│   └── services
├── package.json
├── .env.example
└── .gitignore
```

## Security Notes

- Keep `.env` private and never commit real secrets.
- Use `.env.example` to document required variables without exposing values.
- Rotate any secret that was committed before `.gitignore` was added.
- `node_modules/` should not be committed; install dependencies with `npm install`.
