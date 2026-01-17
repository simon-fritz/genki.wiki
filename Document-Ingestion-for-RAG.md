# Overview

This page documents the ingestion pipeline used to prepare uploaded PDFs for Retrieval-Augmented Generation (RAG). The pipeline is triggered by a Django REST endpoint that receives a PDF, extracts its text, splits it into chunks, generates embeddings using Gemini, and stores vectors in Supabase.

# Actors
* **User**: selects a PDF and initiates upload
* **Client (React)**: sends the PDF to the backend endpoint
* **Server (Django)**: validates, extracts, chunks, embeds, and stores vectors

# Endpoint

POST /api/decks/{deckId}/upload-document/

Content-Type: multipart/form-data
Body fields:

   * file: PDF document

Success Response (201):
```json
{
  "deck": 1,
  "filename": "test.pdf",
  "chunks_ingested": 42
}

```

Error Response (400):

```json
{
  "error": "INGESTION_FAILED",
  "reason": "Explanation of the failure"
}
```

# Pipeline Steps (Server)

### 1. Validation

* Validates the uploaded file using DeckDocumentUploadSerializer
* Rule: only .pdf allowed

### 2. PDF Text Extraction

* Uses pypdf.PdfReader(uploaded_file)
* Extracts text page-by-page via page.extract_text()
* Concatenates page texts into one string
* If no text is extracted → returns a controlled error:

> * Uploaded PDF contains no extractable text.
    Note: scanned PDFs require OCR (not implemented yet).

### 3. Chunking Strategy

Uses LangChain RecursiveCharacterTextSplitter:

* chunk_size = 1000 (characters)
* chunk_overlap = 200 (characters)

This produces overlapping chunks to preserve context across boundaries.

Output: List[str] where each item is a chunk that becomes one vector entry.

### 4. Embedding Model

We generate embeddings using Gemini via LangChain:

* Provider: langchain_google_genai.GoogleGenerativeAIEmbeddings
* Model: models/gemini-embedding-001
* task_type = "RETRIEVAL_DOCUMENT"
* Vector dimension: 3072

Each chunk becomes a 3072-dimensional embedding vector.

### 5. Supabase Vector Storage

We upsert chunk vectors into Supabase via:
```paython
SupabaseVectorStore.from_documents(
    documents=documents,
    embedding=embedding_model,
    client=supabase_client,
    table_name=table_name,
    query_name=query_name,
)
```

Each chunk is stored as a Document(page_content=chunk, metadata=...).

Stored metadata per chunk:

* deck_id: Deck identifier
* deck_name: Deck name
* user_id: Deck owner
* source: original filename

Important: Ensure your Supabase table vector column is configured for dimension 3072.

# Sequence Diagram

<img width="976" height="833" alt="Blank board (2)" src="https://github.com/user-attachments/assets/47399a35-91ba-408a-ada8-4603e6b2bc11" />


# Flow Diagram

<img width="1433" height="594" alt="Sans-titre-2025-11-02-0004" src="https://github.com/user-attachments/assets/dc98b309-7d6c-4454-8af6-ee5a1d9744b1" />



# References (Code)

* cards/views.py → DeckViewSet.upload_document
* uploads/serializers.py → DeckDocumentUploadSerializer
* uploads/services/document_ingestion.py → ingest_document