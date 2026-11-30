# Day 5 – Grocery Store Assistant

## Project Overview
Day 5 focuses on building a knowledge retrieval system for the Grocery Store Assistant using ChromaDB, LangChain and LangGraph.

The assistant can retrieve grocery business information, answer customer questions and maintain conversation history using thread-based memory.

## Objectives
- Create a grocery business knowledge base.
- Store business facts in ChromaDB.
- Build a semantic search tool.
- Integrate the search tool into the existing AI agent.
- Add conversation memory using a checkpointer.
- Test unknown questions and prevent incorrect answers.

## Technologies Used
- Python
- Google Colab
- LangChain
- LangGraph
- ChromaDB
- Sentence Transformers
- Groq LLM
- Google Sheets

## Tasks Completed

### Task 1: Knowledge Base
- Created a collection named `grocery_store` in ChromaDB.
- Added 20 grocery business facts.
- Stored each fact as a separate document.
- Used `all-MiniLM-L6-v2` for text embeddings.

### Task 2: Search Tool
- Created `search_grocery_knowledge`.
- Added a docstring describing the topics covered.
- Implemented semantic search to retrieve relevant grocery information.
- Added a relevance threshold to filter unrelated results.

### Task 3: Agent Integration and Memory
- Integrated the search tool with the Day 4 Grocery Store Assistant.
- Used LangGraph's `InMemorySaver` as a checkpointer.
- Added thread-based conversation memory.
- Tested conversations using different thread IDs.

### Task 4: Unknown Information Testing
Tested questions about information not available in the grocery knowledge base, including:
- Sunday opening hours.
- Delivery charges.
- Product stock availability.

Updated the system prompt to ensure the assistant does not invent missing business information.

### Task 5: Testing and Evaluation
Created 10 test cases covering:
- Grocery product prices.
- Products not listed in the catalogue.
- Delivery charges.
- Store opening hours.
- Product stock availability.

**Initial testing result:** 8/10 tests passed (80%).

**Final testing result:** Update this section with the verified result after retesting the two failed cases.

## Grocery Product Catalogue

| Product | Price |
|---|---:|
| Basmati Rice | ₹120/kg |
| Wheat | ₹40/kg |
| Sugar | ₹45/kg |
| Apples | ₹100/kg |
| Sunflower Oil | ₹150/litre |

Stock availability is not guaranteed by catalogue listing.

## Key Learning Outcomes
- Understanding vector databases and embeddings.
- Creating semantic search using ChromaDB.
- Building custom LangChain tools.
- Integrating retrieval tools with AI agents.
- Understanding conversation memory and thread IDs.
- Improving AI responses to prevent hallucinations.

## Conclusion
Successfully extended the Grocery Store Assistant with a ChromaDB-based knowledge retrieval system, semantic search and conversation memory. The assistant can retrieve relevant business information and handle unknown questions more responsibly.

## Author
Grocery Store Assistant – DriveReady AI Agents Workshop

**Repository:** `24P31A42V0_DriveReady_OPC_2026`
