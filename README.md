# Vibe Matcher

A product recommendation system that matches fashion items based on user-described vibes using semantic embeddings and vector search.

## Overview

This project demonstrates a vibe-based product matcher that uses Google's Gemini API for generating text embeddings and Pinecone for efficient vector similarity search. Instead of OpenAI's API, Gemini is used as I do not have access to an OpenAI API key.

The system takes a textual description of a desired "vibe" (e.g., "cozy festival outfit") and finds the most similar products from a dataset based on their descriptions.

## Features

- Semantic search using text embeddings
- Cosine similarity matching
- Integration with Pinecone vector database for scalable search
- Performance comparison between local sklearn implementation and Pinecone
- Visualization of search results and latency metrics

## Dependencies

- pandas
- google-generativeai
- python-dotenv
- scikit-learn
- numpy
- matplotlib
- pinecone-client

## Installation

1. Clone the repository:
   ```bash
   git clone <repository-url>
   cd nexora
   ```

2. Install dependencies:
   ```bash
   pip install pandas google-generativeai python-dotenv scikit-learn numpy matplotlib pinecone-client
   ```

3. Set up environment variables:
   Create a `.env` file in the root directory with your API keys:
   ```
   GEMINI_API_KEY=your_gemini_api_key_here
   PINECONE_API_KEY=your_pinecone_api_key_here
   ```

## Usage

Run the Jupyter notebook `vibe_matcher.ipynb` to see the implementation:

1. Load and prepare the product data
2. Generate embeddings using Gemini
3. Perform similarity search using sklearn
4. Set up Pinecone index and upsert embeddings
5. Query using Pinecone for faster, scalable search


Example queries:
- "cozy festival outfit"
- "energetic urban chic"
- "elegant formal wear"


## Project Structure

- `vibe_matcher.ipynb`: Main Jupyter notebook with implementation
- `README.md`: This file


