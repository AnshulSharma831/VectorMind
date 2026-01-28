# Quick Setup Guide

## Step-by-Step Setup

### 1. Backend Setup

```bash
# Install backend dependencies
npm install --legacy-peer-deps
```

### 2. Frontend Setup

```bash
# Navigate to client directory
cd client

# Install frontend dependencies
npm install

# Go back to root
cd ..
```

### 3. Environment Configuration

Create a `.env` file in the root directory with:

```env
GEMINI_API_KEY=your_gemini_api_key
PINECONE_API_KEY=your_pinecone_api_key
PINECONE_INDEX_NAME=your_index_name
PORT=5000
```

### 4. Running the Application

**Terminal 1 - Start Backend:**
```bash
npm start
```

**Terminal 2 - Start Frontend:**
```bash
cd client
npm run dev
```

### 5. Access the Application

- Frontend: http://localhost:3000
- Backend API: http://localhost:5000

## Troubleshooting

### Issue: Port Already in Use
- Change PORT in `.env` or kill the process using port 5000

### Issue: Module Not Found
- Run `npm install --legacy-peer-deps` in root directory
- Run `npm install` in client directory

### Issue: Pinecone Connection Error
- Verify PINECONE_API_KEY and PINECONE_INDEX_NAME in `.env`
- Ensure the index exists in your Pinecone dashboard

### Issue: PDF Upload Fails
- Check file size (max 10MB)
- Ensure file is a valid PDF
- Check that `uploads/` directory exists (created automatically)

## First Time Usage

1. Open http://localhost:3000 in your browser
2. Drag and drop a PDF file or click to upload
3. Wait for indexing to complete (progress bar will show)
4. Start asking questions about your PDF!
