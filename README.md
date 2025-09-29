IPL Player Similarity Search with ChromaDB
This project demonstrates how to use LangChain, ChromaDB, and Sentence-Transformers to perform a semantic similarity search on a small dataset of IPL players.

📖 Overview
The core of this project is a vector database that stores information about IPL players. Instead of searching by keywords, we use embeddings to find players with similar characteristics based on a query. This is useful for finding related content even if the exact words aren't present.

Key Components:
LangChain: A framework for developing applications powered by language models. We use it to manage our documents and integrate with the vector store.

ChromaDB: An open-source vector database that makes it easy to store and query vector embeddings. We use it to persist our data and perform searches.

HuggingFace Embeddings: A library that provides pre-trained models to convert text into numerical vectors (embeddings). The all-MiniLM-L6-v2 model is used here for its efficiency and strong performance.

Jupyter Notebook: The environment where the code is run, allowing for step-by-step execution and inspection of results.

🚀 How It Works
Setup: We install the necessary libraries, including langchain, chromadb, and sentence-transformers.

Data Preparation: We define a small dataset of IPL players as LangChain Documents, which include the player's description (page_content) and their team (metadata).

Vectorization: Using a HuggingFaceEmbeddings model, each player's description is converted into a numerical vector. This process captures the semantic meaning of the text.

Vector Store Creation: We initialize a Chroma vector store, specifying a persistence directory and collection name. The vectorized documents are then added to this store.

Similarity Search:

Basic Search: A query is embedded, and the vector store finds the most similar player documents.

Search with Score: This shows the similarity score for each result, indicating how closely they match the query.

Search with Filtering: We demonstrate how to filter results based on metadata, like finding all players from a specific team.

🛠️ Usage
Prerequisites
Python 3.8+

Jupyter Notebook or Google Colab

Installation
Clone this repository and install the required packages.

Bash

pip install -r requirements.txt
(Note: The requirements.txt file should be created from the project's dependencies.)

Alternatively, you can run the following commands directly in your Jupyter Notebook cells:

Python

!pip install langchain langchain-community chromadb sentence-transformers
!pip install tiktoken pypdf
Running the Notebook
Open the chroma.ipynb notebook in Jupyter or upload it to Google Colab.

Run the cells sequentially.

Observe the outputs to see how the vector database is created and how different types of searches yield relevant results.

📈 Results and Observations
The notebook showcases a few key examples:

A search for "Who among these are a bowler" successfully identifies Jasprit Bumrah and Rohit Sharma, even though Rohit is primarily a batsman, due to the semantic context of a team captain often being a key player.

The similarity_search_with_score function provides a confidence score for each result, helping to gauge the relevance of the matches. Lower scores indicate a closer match.

The filter functionality demonstrates the power of combining semantic search with structured metadata, allowing for highly specific queries like finding all players from "Chennai Super Kings."

This project provides a simple yet effective introduction to building a basic RAG (Retrieval-Augmented Generation) system, where a vector database is used to retrieve relevant context for a given query.
