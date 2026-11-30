# Day 4 – AI Agents | Grocery Store Assistant

## Project Overview

This project develops an AI-powered Grocery Store Assistant using LangChain, Groq LLM, Pydantic, and Google Sheets.

The assistant helps customers get grocery product prices, check product catalogue listings, and save customer order details automatically.

## Technologies Used

- Python
- LangChain
- Groq LLM (`openai/gpt-oss-20b`)
- Pydantic
- Google Colab
- Google Sheets
- GSpread

## Tasks Completed

### Task 1: Create Grocery Store Tools

Created two custom tools using LangChain's `@tool` decorator.

1. `get_product_price` – Retrieves grocery product prices from the store catalogue.
2. `check_product_availability` – Checks whether a product is listed in the catalogue.

**Product Catalogue:**

| Product | Price |
|---|---:|
| Basmati Rice | ₹120/kg |
| Wheat | ₹40/kg |
| Sugar | ₹45/kg |
| Apples | ₹100/kg |
| Sunflower Oil | ₹150/litre |

### Task 2: Structured Output with Pydantic

Created a Pydantic model named `GroceryOrder` to extract structured information from customer messages.

**Fields:**
- Customer Name
- Product Name
- Quantity
- Unit
- Delivery Location
- Phone Number

Tested the structured output using five different customer messages in English and Telugu.

### Task 3: Google Sheets Integration

Created a Google Sheet named **Grocery Store Orders**.

Developed a custom tool named `log_grocery_order` to save extracted customer order details into Google Sheets.

Successfully tested the tool and verified the saved records.

### Task 4: Build the AI Agent

Created a Grocery Store AI Agent using LangChain's `create_agent`.

Integrated the following tools:

- `get_product_price`
- `check_product_availability`
- `log_grocery_order`

Configured a system prompt with grocery business information and customer interaction rules.

Tested the agent for product prices, catalogue listings, unlisted products, and order logging.

## Business Rules

- Never invent product prices or availability.
- Catalogue listing does not guarantee stock availability.
- If a product is not listed, the assistant responds: "I'll check with the owner."
- Never promise unconfirmed delivery coverage or delivery times.
- Saving an order does not mean delivery is confirmed.
- Handle customer messages politely in English and Telugu.

## Project Files

```text
Day-4/
│
├── task4.ipynb
└── README.md
```

## Outcome

Successfully developed a Grocery Store AI Assistant capable of answering customer queries, extracting structured grocery order information, and saving order records into Google Sheets using LangChain tools and a Groq-powered AI agent.

---

**Project:** DriveReady – AI Agents | One Person Company Workshop

**Business Adaptation:** Grocery Store Assistant
