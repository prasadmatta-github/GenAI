
# Introduction to Retrieval-Augmented Generation (RAG)

[<- Back to Home](../README.md)

## 1. What is RAG?

RAG stands for Retrieval-Augmented Generation.

Let's understand the three words separately.

- Retrieval: Finding information from available documents.
- Augmented: Adding or improving something with additional information.
- Generation: Creating a response using an AI model.

In simple language:

RAG is a technique that allows an AI application to search for
relevant information from external documents and use that
information to answer a user's question.

### A simple real-world example

Imagine you are a student.

Your school has 500 textbooks. You want to know:

"What is photosynthesis?"

You could:
1. Read all 500 textbooks.
2. Search for the chapter about photosynthesis.
3. Find the relevant information.
4. Read it.
5. Explain the answer in your own words.

RAG works in a similar way.

Instead of manually searching through textbooks, an AI application
searches the documents and gives the relevant information to an LLM.

The LLM then prepares an understandable answer.

## 2. Why do we need RAG?

Let's first understand a problem with traditional LLMs.

An LLM learns patterns from the information used during its
training process.

However, it may not know:
- Your company's internal documents.
- Your organization's latest policies.
- A newly uploaded PDF.
- Today's product information.
- Private business information.

For example:

You ask a general AI model:

"What is our company's leave policy?"

The model may not know the answer because your company documents
were not part of its training data.

RAG solves this problem by allowing the application to retrieve
information from your company's documents before generating
the answer.

## 3. How does RAG work?

RAG has two major phases.

### Phase 1: Indexing (Preparing the knowledge)

This happens before a user asks a question.

Step 1: Collect documents.

Example:
- PDF files
- Word documents
- Excel files
- Web pages
- Database records

Step 2: Extract text.

Convert the documents into readable text.

Step 3: Split text into smaller pieces.

These smaller pieces are called chunks.

Step 4: Generate embeddings.

Convert each chunk into a numerical representation called
an embedding.

Step 5: Store the embeddings.

Save the embeddings and their associated text and metadata
in a vector database or another searchable index.

### Phase 2: Retrieval and Generation (Answering questions)

This happens when a user asks a question.

Step 1: Receive the question.

Example:

"What is the company's annual leave policy?"

Step 2: Convert the question into an embedding.

Step 3: Search the knowledge database.

Find document chunks that are similar to the question.

Step 4: Retrieve relevant information.

Collect the best matching chunks.

Step 5: Send the information to the LLM.

The LLM receives:
- User question
- Retrieved information
- Instructions on how to answer

Step 6: Generate the answer.

The LLM creates a response using the retrieved information.

## 4. RAG architecture diagram

```text
                 DOCUMENTS
                     |
                     v
               DATA INGESTION
                     |
                     v
              TEXT EXTRACTION
                     |
                     v
                  CHUNKING
                     |
                     v
                 EMBEDDING
                     |
                     v
               VECTOR STORAGE
                     |
              INDEXING COMPLETE
                     |
==================================
                     |
                 USER QUERY
                     |
                     v
              QUERY EMBEDDING
                     |
                     v
                RETRIEVAL
                     |
                     v
              RELEVANT CHUNKS
                     |
                     v
                LLM MODEL
                     |
                     v
               FINAL ANSWER
```

## 5. Where is RAG used?

### Example 1: Company knowledge assistant

Employees ask questions about:
- HR policies
- Leave policies
- Company procedures
- Internal documentation

RAG searches internal documents to answer.

### Example 2: Customer support chatbot

Customers ask questions about:
- Product features
- Return policies
- Delivery information
- Troubleshooting instructions

RAG retrieves information from support documentation.

### Example 3: Educational assistant

Students ask questions about uploaded textbooks.

RAG retrieves relevant textbook sections and explains them.

### Example 4: Legal document assistant

Lawyers search through large collections of legal documents
and retrieve relevant sections.

Important: Answers must be verified by qualified professionals.

## 6. What are the advantages of RAG?

1. Can use external and private knowledge sources.
2. Documents can be updated without retraining the LLM.
3. Can provide references to source documents.
4. Can reduce unsupported answers when retrieval is accurate.
5. Supports large document collections.
6. Can use different LLM providers.

## 7. What are the limitations?

1. Poor documents lead to poor answers.
2. Incorrect chunking can lose important context.
3. Retrieval may return irrelevant information.
4. Large context increases processing cost.
5. LLMs can still produce incorrect answers.
6. Data security must be handled carefully.

## 8. What are the alternatives to RAG?

| Approach | Description |
|---|---|
| Fine-tuning | Further trains a model on examples |
| Long-context LLM | Provides documents directly in the prompt |
| Traditional search | Searches using keywords |
| Knowledge graphs | Represents information as connected entities |
| Database queries | Retrieves structured records |

These approaches are not always replacements for RAG.
They can also be combined with RAG.

## 9. When should you use RAG?

Use RAG when:
- Your information changes frequently.
- You need to search private documents.
- You want answers based on specific knowledge sources.
- You need source references.
- Your knowledge base is too large to put entirely into a prompt.

## 10. Key takeaways

RAG is a method that connects an LLM with external knowledge.

Remember:

- Ingestion prepares the data.
- Chunking divides documents.
- Embeddings represent text numerically.
- Retrieval finds relevant information.
- Generation creates the final answer.

## 11. Next topic

[What is an LLM?](02-what-is-an-llm.md)

[Back to Home](../README.md)
