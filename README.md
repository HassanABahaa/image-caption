# Image Captioner Backend - Technical Documentation

Welcome to the **Image Captioner Backend**. This repository contains the core logic for the image analysis system, providing a robust Node.js/Express interface that bridges the frontend application with an AI-powered image captioning microservice.

---

## 🏗 Architecture Overview

The system follows a **Modular Monolith** pattern, designed for easy scalability and maintenance.

- **Primary Stack:** Node.js (ES Modules), Express.js.
- **Database:** MongoDB (Mongoose) for persistent storage of image metadata and captions.
- **AI Integration:** Acts as a proxy/orchestrator for a FastAPI-based AI service.
- **File Storage:** Local disk storage via `Multer` (can be swapped for S3/Cloudinary in production).

---

## 📁 Project Structure

```text
backend/
├── DB/                     # Database Configuration & Models
│   ├── connection.js       # MongoDB connection logic
│   └── models/             # Mongoose schemas (Caption history)
├── src/
│   ├── modules/            # Business Logic
│   │   └── caption/        # Caption generation & history management
│   │       ├── caption.controller.js
│   │       └── caption.router.js
│   └── middleware/         # Custom Middlewares (Validation, Uploads)
├── uploads/                # Local storage for analyzed images
├── index.js                # Entry point & App initialization
└── .env                    # Environment configuration
```

---

## 🤖 AI Service Integration

The backend is configured to communicate with an external AI microservice (typically running on Python/FastAPI).

### AI Request Flow:
1.  Backend receives an image file via `multipart/form-data`.
2.  Image is saved locally to the `uploads/` directory.
3.  Backend creates a `Readable Stream` of the file and forwards it to the `AI_API_URL`.
4.  The AI service processes the image and returns bilingual captions.

### Expected AI Response Schema:
```json
{
  "english_caption": "A brown dog sitting on grass",
  "arabic_caption": "كلب بني يجلس على العشب"
}
```

---

## 🚀 API Endpoints

### 1. Generate Caption
- **URL:** `/api/caption`
- **Method:** `POST`
- **Content-Type:** `multipart/form-data`
- **Payload:**
  - `image`: The image file (File)
- **Success Response (200):**
  ```json
  {
    "caption": "English Caption | Arabic Caption"
  }
  ```

### 2. Get Analysis History
- **URL:** `/api/caption/history`
- **Method:** `GET`
- **Success Response (200):**
  ```json
  {
    "history": [
      {
        "id": "60d...",
        "image": "http://localhost:4000/uploads/image.jpg",
        "caption": "English | Arabic",
        "date": "May 1, 6:30 PM"
      }
    ]
  }
  ```

---

## ⚙️ Configuration (.env)

| Variable | Description | Default |
| :--- | :--- | :--- |
| `PORT` | Port the backend server runs on | `4000` |
| `MONGO_URI` | MongoDB Connection String | Required |
| `AI_API_URL` | Endpoint for the AI service | Required |
| `AI_API_KEY` | (Optional) API Key for the AI service | - |

---

## 🛠 Setup & Development

1.  **Install Dependencies:**
    ```bash
    npm install
    ```
2.  **Environment Setup:** Create a `.env` file based on `.env.example`.
3.  **Run Development Server:**
    ```bash
    npm run dev
    ```
4.  **Production Mode:**
    ```bash
    npm start
    ```

---

## 💡 AI/Backend Team Notes
- **Extensibility:** The `caption.controller.js` is designed to be AI-agnostic. You can easily swap the `AI_API_URL` to point to any service that follows the request/response pattern.
- **Database Schema:** The `caption.model.js` stores both captions separately. This allows for future features like language-specific searches or filters.
- **Error Handling:** The system includes a fallback mock response if `AI_API_URL` is not defined, facilitating frontend development even when the AI service is offline.
