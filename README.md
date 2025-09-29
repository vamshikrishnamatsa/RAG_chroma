# IPL Player Similarity Search with ChromaDB

This project demonstrates how to use **LangChain**, **ChromaDB**, and **Sentence-Transformers** to perform a semantic similarity search on a small dataset of IPL players.

---

## 📖 Overview

The core of this project is a **vector database** that stores information about IPL players. Instead of searching by keywords, we use **embeddings** to find players with similar characteristics based on a query. This is useful for finding related content even if the exact words aren't present.

### Key Components:

* **LangChain**: A framework for developing applications powered by language models. We use it to manage our documents and integrate with the vector store.
* **ChromaDB**: An open-source vector database that makes it easy to store and query vector embeddings. We use it to persist our data and perform searches.
* **HuggingFace Embeddings**: A library that provides pre-trained models to convert text into numerical vectors (embeddings). The `all-MiniLM-L6-v2` model is used here for its efficiency and strong performance.
* **Jupyter Notebook**: The environment where the code is run, allowing for step-by-step execution and inspection of results.

---

## 🚀 How It Works

1.  **Setup**: We install the necessary libraries, including `langchain`, `chromadb`, and `sentence-transformers`.
2.  **Data Preparation**: We define a small dataset of IPL players as LangChain Documents, which include the player's description (`page_content`) and their team (`metadata`).
3.  **Vectorization**: Using a `HuggingFaceEmbeddings` model, each player's description is converted into a numerical vector. This process captures the semantic meaning of the text.
4.  **Vector Store Creation**: We initialize a Chroma vector store, specifying a persistence directory and collection name. The vectorized documents are then added to this store.
5.  **Similarity Search**:
    * **Basic Search**: A query is embedded, and the vector store finds the most similar player documents.
    * **Search with Score**: This shows the similarity score for each result, indicating how closely they match the query.
    * **Search with Filtering**: We demonstrate how to filter results based on metadata, like finding all players from a specific team.

---

