# Day 6 – Grocery Store Assistant: Intent Routing with LangGraph

## Project Overview
This project implements an AI-powered intent routing workflow for a Grocery Store Assistant using LangGraph and a Groq LLM.

The system identifies the customer's intent and routes the message to the appropriate handler.

## Objectives
- Define workflow state using `TypedDict`.
- Build an AI-based intent classifier using structured output.
- Create intent categories using `Literal`.
- Build a LangGraph workflow with multiple nodes.
- Implement conditional routing.
- Visualize the workflow graph.
- Test every routing branch using streamed outputs.

## Technologies Used
- Python
- Google Colab
- LangChain
- LangGraph
- Groq LLM (`openai/gpt-oss-20b`)
- Pydantic
- Typing (`TypedDict`, `Literal`)

## Workflow Design

The workflow contains three customer intent categories:

| Intent | Description | Example |
|---|---|---|
| `order` | Customer wants to place a grocery order | I want 2 kg of Basmati rice |
| `faq` | Customer asks about products, prices or delivery | What is the price of sugar? |
| `other` | Greetings or unrelated messages | Hello, good morning! |

### Graph Structure

```text
             START
                |
                v
        classify_intent
                |
          Conditional
            Routing
          /    |    \
         /     |     \
        v      v      v
      ORDER   FAQ    OTHER
        |      |       |
        v      v       v
  handle_order handle_faq handle_other
        |      |       |
        v      v       v
               END
```

## Implementation

### 1. State Definition
Created a `GroceryState` using `TypedDict` with three fields:
- `message`
- `intent`
- `response`

### 2. Intent Classification
Created an `IntentClassifier` using Pydantic and `Literal` with three possible intents:
- `order`
- `faq`
- `other`

Connected the structured classifier to the Groq LLM.

### 3. Workflow Nodes
Implemented four nodes:
- `classify_intent`
- `handle_order`
- `handle_faq`
- `handle_other`

### 4. Conditional Routing
Implemented a routing function that selects the appropriate handler based on the predicted intent.

### 5. Graph Visualization
Created and visualized the LangGraph workflow in Google Colab using Mermaid.

### 6. Streaming and Testing
Executed the graph using `graph.stream()` with `stream_mode="updates"` and collected the streamed outputs.

## Test Results

| Customer Message | Expected Intent | Predicted Intent | Handler | Result |
|---|---|---|---|---|
| I want 2 kg of Basmati rice | order | order | handle_order | PASS |
| What is the price of sugar? | faq | faq | handle_faq | PASS |
| Hello, good morning! | other | other | handle_other | PASS |

**Total Tests:** 3

**Passed:** 3

**Failed:** 0

**Accuracy:** 100% (3/3 test cases)

## Learning Outcomes
- Understood how to define state using `TypedDict`.
- Learned structured intent classification using an LLM.
- Understood LangGraph nodes and edges.
- Implemented conditional routing using `Literal`.
- Visualized a workflow graph.
- Tested multiple execution paths using streaming.

## Current Limitations
- Order and FAQ nodes currently return basic responses.
- Actual order logging and grocery knowledge retrieval are not integrated into these Day 6 handler nodes.
- Delivery and stock availability are not confirmed by this workflow.

## Conclusion
Successfully implemented an intent-based Grocery Store Assistant workflow using LangGraph and Groq. The system correctly classified and routed all three test messages, achieving 3/3 successful tests.

