# StudyMate — PDF Chatbot

## Overview
A document question-answering project designed to let a user ask questions about uploaded PDF material.

## Technologies
The project notes indicate use of Python, Streamlit, PyMuPDF, Sentence Transformers (all-MiniLM-L6-v2), FAISS retrieval, and IBM Watsonx with a Mixtral instruction model. Confirm the exact versions and configuration from the source code before publishing.

## Workflow
1. Load and extract text from a PDF.
2. Split the extracted text into chunks.
3. Create embeddings and index them for retrieval.
4. Retrieve relevant chunks for a user question.
5. Generate an answer using the configured language model.

## Files to add
- Application source code
- Dependency list
- Setup instructions
- Screenshots with sample PDFs that you are permitted to share

## Evaluation
Document tested file types, response quality checks, and known limitations after running the application.
