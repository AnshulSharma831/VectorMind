# RAG Chatbot Application

A full-stack RAG (Retrieval-Augmented Generation) application that allows users to upload PDF documents and ask questions about them using an AI-powered chatbot.

## Features

- 📄 **PDF Upload**: Drag and drop or click to upload PDF files
- 🔄 **Vector Database**: Automatic indexing to Pinecone vector database
- 💬 **Interactive Chatbot**: Ask questions about uploaded PDFs
- 🎨 **Modern UI**: Beautiful, responsive React interface
- 🔁 **Overwrite Support**: New PDF uploads automatically replace existing vectors

## Tech Stack

### Backend
- Node.js with Express
- LangChain for document processing
- Google Gemini AI for embeddings and generation
- Pinecone for vector database
- Multer for file uploads

### Frontend
- React with Vite
- Axios for API calls
- Modern CSS with animations

## Prerequisites

- Node.js (v18 or higher)
- npm or yarn
- Pinecone account and API key
- Google Gemini API key

## Setup Instructions

### 1. Install Backend Dependencies

```bash
npm install
```

### 2. Install Frontend Dependencies

```bash
cd client
npm install
cd ..
```

### 3. Environment Variables

Create a `.env` file in the root directory:

```env
GEMINI_API_KEY=your_gemini_api_key_here
PINECONE_API_KEY=your_pinecone_api_key_here
PINECONE_INDEX_NAME=your_pinecone_index_name_here
PORT=5000
```

**Note**: Make sure your Pinecone index is already created in your Pinecone dashboard.

### 4. Run the Application

#### Option 1: Run Backend and Frontend Separately

**Terminal 1 - Backend:**
```bash
npm start
```

**Terminal 2 - Frontend:**
```bash
cd client
npm run dev
```

#### Option 2: Run Both (if you have a process manager)

The backend will run on `http://localhost:5000`
The frontend will run on `http://localhost:3000`

## Usage

1. **Start the application** (both backend and frontend)
2. **Upload a PDF**: 
   - Drag and drop a PDF file onto the upload area, or
   - Click to browse and select a PDF file
3. **Wait for indexing**: The PDF will be processed and indexed to Pinecone (this may take a few moments)
4. **Start chatting**: Once indexed, the chatbot interface will appear
5. **Ask questions**: Type your questions about the PDF content
6. **Upload new PDF**: Click "Upload New PDF" to replace the current document

## Project Structure

```
rag-app/
├── server.js              # Express backend server
├── index.js               # Original indexing script (legacy)
├── query.js               # Original query script (legacy)
├── package.json           # Backend dependencies
├── .env                   # Environment variables (create this)
├── uploads/               # Uploaded PDF files (auto-created)
├── client/                # React frontend
│   ├── src/
│   │   ├── components/
│   │   │   ├── PDFUpload.jsx
│   │   │   ├── PDFUpload.css
│   │   │   ├── Chatbot.jsx
│   │   │   └── Chatbot.css
│   │   ├── App.jsx
│   │   ├── App.css
│   │   ├── main.jsx
│   │   └── index.css
│   ├── package.json       # Frontend dependencies
│   └── vite.config.js
└── README.md
```

## API Endpoints

### `POST /api/upload-pdf`
Upload a PDF file.
- **Body**: FormData with `pdf` field
- **Response**: `{ message, filename }`

### `POST /api/index-pdf`
Index uploaded PDF to Pinecone (overwrites existing vectors).
- **Body**: `{ filename }`
- **Response**: `{ message, chunks }`

### `POST /api/chat`
Send a chat message.
- **Body**: `{ question, sessionId }`
- **Response**: `{ response, sessionId }`

### `POST /api/clear-history`
Clear chat history for a session.
- **Body**: `{ sessionId }`
- **Response**: `{ message }`

### `GET /api/health`
Health check endpoint.
- **Response**: `{ status: 'OK' }`

## Notes

- PDF files are limited to 10MB
- The vector database will be overwritten each time a new PDF is uploaded
- Chat history is maintained per session
- The application uses Google's `text-embedding-004` for embeddings and `gemini-2.5-flash` for generation

## Troubleshooting

1. **Port already in use**: Change the PORT in `.env` or kill the process using the port
2. **Pinecone connection error**: Verify your API key and index name in `.env`
3. **PDF upload fails**: Check file size (max 10MB) and ensure it's a valid PDF
4. **CORS errors**: Ensure backend is running and proxy is configured in `vite.config.js`

## License

ISC
