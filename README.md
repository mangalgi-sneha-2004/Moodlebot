# Moodlebot

# MoodleBot – RAG-Based LLM Chatbot for Higher Education

MoodleBot is a Django- and Retrieval-Augmented Generation (RAG)-based chatbot built as my final-year B.Tech major project (CSE – AI & ML, 2026). It helps students get accurate, syllabus-grounded answers for **Databases and Information Systems** instead of generic or hallucinated LLM responses.

## Key Features
- **Grounded Answers (RAG):** Retrieves relevant course context before generating responses using the OpenAI API.
- **Local Caching:** Caches responses for repeated queries to improve load speed and reduce redundant API calls.
- **Test-Backed:** Verified against representative student questions from the Databases and Information Systems syllabus.

## Repository Structure
*(This repository contains the core source files; virtual environments, cache files, and large local artifacts are excluded to keep the repo lightweight.)*

- `rag_engine.py` — Core Retrieval-Augmented Generation pipeline (context retrieval, prompt construction, and LLM response generation).
- `manage.py` — Django entry-point script for managing and running the application.
- `test_data.*` — Sample syllabus questions/data used to evaluate retrieval and answer accuracy.
- `test_chatbot.py` — Script to test chatbot responses against sample student queries.

## Tech Stack
- **Language:** Python
- **Web Framework:** Django
- **AI / LLM:** Retrieval-Augmented Generation (RAG), OpenAI API
- **Optimization:** Local caching

## Setup & Usage
1. Clone the repository:
   ```bash
   git clone [https://github.com/](https://github.com/)<your-username>/<your-repo-name>.git
   cd <your-repo-name>
