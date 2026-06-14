# Complete Backend

A lightweight Node.js and Express backend for creating and retrieving posts with image uploads. Images are uploaded to ImageKit, while post metadata is stored in MongoDB through Mongoose.

## Features

- Create posts with an uploaded image and caption
- Store uploaded images in ImageKit
- Persist post records in MongoDB
- Retrieve all saved posts
- Simple Express API structure with separated database, model, and storage service layers

## Tech Stack

- Node.js
- Express
- MongoDB
- Mongoose
- Multer
- ImageKit
- dotenv

## Project Structure

```text
.
├── server.js
├── src
│   ├── app.js
│   ├── db
│   │   └── db.js
│   ├── models
│   │   └── post.model.js
│   └── services
│       └── storage.service.js
├── package.json
└── readme.md
```

## Getting Started

### Prerequisites

- Node.js 18 or newer
- MongoDB connection string
- ImageKit private key

### Installation

Install dependencies:

```bash
npm install
```

If you are setting up the project from scratch, install the core packages with:

```bash
npm install express mongoose dotenv multer @imagekit/nodejs
```

These packages provide the server framework, MongoDB integration, environment variable support, file upload handling, and ImageKit storage integration.

Create a `.env` file in the project root:

```env
MONGO_URI=your_mongodb_connection_string
IMAGEKIT_PRIVATE_KEY=your_imagekit_private_key
```

Start the server:

```bash
node server.js
```

The API runs on:

```text
http://localhost:3000
```

## API Reference

### Create Post

Uploads an image to ImageKit and stores the post in MongoDB.

```http
POST /create-post
```

Request type: `multipart/form-data`

| Field     | Type   | Required | Description               |
| --------- | ------ | -------- | ------------------------- |
| `image`   | File   | Yes      | Image file to upload      |
| `caption` | String | No       | Text caption for the post |

Example:

```bash
curl -X POST http://localhost:3000/create-post \
  -F "image=@/path/to/image.jpg" \
  -F "caption=My first post"
```

Successful response:

```json
{
  "message": "Post created successfully",
  "post": {
    "_id": "post_id",
    "image": "https://ik.imagekit.io/example/image.jpg",
    "caption": "My first post"
  }
}
```

### Get Posts

Returns all saved posts.

```http
GET /posts
```

Example:

```bash
curl http://localhost:3000/posts
```

Successful response:

```json
{
  "message": "Post fetched successfully",
  "posts": [
    {
      "_id": "post_id",
      "image": "https://ik.imagekit.io/example/image.jpg",
      "caption": "My first post"
    }
  ]
}
```

## Environment Variables

| Variable               | Required | Description                                      |
| ---------------------- | -------- | ------------------------------------------------ |
| `MONGO_URI`            | Yes      | MongoDB connection string used by Mongoose       |
| `IMAGEKIT_PRIVATE_KEY` | Yes      | Private API key used to upload files to ImageKit |

## Available Scripts

The project currently does not define a production start script. Run the server directly with:

```bash
node server.js
```

## Notes

- The server currently listens on port `3000`.
- Uploaded files are stored in memory before being sent to ImageKit.
- Keep `.env` values private and do not commit credentials to version control.
