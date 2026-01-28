# Troubleshooting Guide

## Fixed Issues

### 1. Enhanced Error Handling
- Added comprehensive error logging to identify exact failure points
- Added file existence checks before processing
- Added environment variable validation
- Improved error messages for better debugging

### 2. PDF Indexing Error (500)
The server now:
- Validates PDF file exists before processing
- Checks all required environment variables
- Provides detailed error messages
- Logs errors with stack traces for debugging

## How to Debug

### Step 1: Check Server Logs
When you see a 500 error, check your backend terminal (where `npm start` is running) for detailed error messages.

### Step 2: Verify Environment Variables
Ensure your `.env` file has:
```env
GEMINI_API_KEY=your_actual_key
PINECONE_API_KEY=your_actual_key
PINECONE_INDEX_NAME=your_actual_index_name
PORT=5000
```

### Step 3: Check Common Issues

#### Issue: "PDF file not found"
- **Cause**: File wasn't uploaded correctly
- **Solution**: Try uploading again, check `uploads/` directory exists

#### Issue: "API key error"
- **Cause**: Missing or invalid API keys
- **Solution**: Verify your `.env` file has correct keys

#### Issue: "Pinecone index error"
- **Cause**: Index doesn't exist or wrong name
- **Solution**: 
  1. Go to Pinecone dashboard
  2. Verify index name matches `PINECONE_INDEX_NAME`
  3. Ensure index is created and active

#### Issue: "Embedding generation failed"
- **Cause**: Gemini API key issue or quota exceeded
- **Solution**: 
  1. Check Gemini API key is valid
  2. Check API quota/limits
  3. Verify `text-embedding-004` model is available

### Step 4: Test Individual Components

#### Test PDF Upload
```bash
# Check if uploads directory exists
ls uploads/

# Check if file was uploaded
# Look for files in uploads/ directory
```

#### Test Pinecone Connection
You can test Pinecone connection by checking the server logs when indexing starts. Look for:
- "Pinecone configured..." message
- Any connection errors

#### Test Embeddings
The server will log "Embedding model configured..." if embeddings setup succeeds.

## Common Error Messages

### "Failed to index PDF"
This is a generic error. Check server logs for the actual error:
- Look for lines starting with "❌ Indexing error"
- Check the "Error message:" line
- Review the stack trace if available

### "Could not clear existing vectors"
This is a warning, not an error. The indexing will continue, but old vectors may remain. This is usually fine for testing.

## Next Steps if Error Persists

1. **Check Server Console**: Look at the backend terminal for detailed error messages
2. **Verify API Keys**: Test your API keys independently
3. **Check Pinecone Dashboard**: Ensure index exists and is accessible
4. **Test with Smaller PDF**: Try with a small PDF first to isolate the issue
5. **Check Network**: Ensure server can reach Pinecone and Gemini APIs

## Getting Help

When reporting issues, include:
1. Full error message from server console
2. Error message from browser console
3. Your `.env` file structure (without actual keys)
4. PDF file size and type
5. Server logs around the time of error
