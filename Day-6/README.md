# Day 6 – Workflows, Planning and LangGraph

## Project: ByteFix Electronics Repair

### Overview
Day 6 focuses on building an intelligent workflow using **LangGraph**. This project extends the ByteFix Electronics Repair AI assistant developed during Days 1–5.

The workflow classifies customer messages and routes them to the appropriate agent for handling repair bookings, frequently asked questions, or general conversations.

### Objectives
- Understand workflows and AI agents.
- Implement an intent classifier.
- Create a shared workflow state using `TypedDict`.
- Build multiple focused agents.
- Implement nodes and edges using LangGraph.
- Configure conditional routing.
- Visualize the workflow graph.
- Test different execution paths.
- Observe workflow execution using streaming updates.

### Technologies Used
- Python
- Google Colab
- Groq LLM – `openai/gpt-oss-20b`
- LangChain
- LangGraph
- ChromaDB
- Pydantic

### Existing Day 5 Features Reused
The Day 6 workflow continues the ByteFix business logic developed earlier:

| Feature | Description |
|---|---|
| Repair services | Screen replacement, battery replacement, keyboard repair and OS installation |
| Price lookup | Calculates repair costs |
| Technician availability | Checks shop timings |
| Booking validation | Uses Pydantic `RepairBooking` |
| FAQ knowledge base | Stores 16 business facts in ChromaDB |
| FAQ search | Retrieves relevant business information |
| Conversation memory | Uses `InMemorySaver` for the focused agents |

### Workflow Architecture

Customer Message → Intent Classifier → Conditional Router

The router directs the message into one of three paths:

1. **Order Agent:** Handles laptop repair booking requests, collects required information and validates bookings.
2. **FAQ Agent:** Answers questions about prices, warranty, timings, policies and services.
3. **Other Node:** Handles greetings and unrelated messages with a general response.

All three paths return a reply and finish at the END node.

### Implementation Steps
1. Install the required Python packages.
2. Initialize the Groq language model using Colab Secrets.
3. Reuse the ByteFix service catalogue and business information.
4. Define repair tools and the ChromaDB FAQ search tool.
5. Create the workflow state using `TypedDict`.
6. Implement an intent classifier with three categories: `order`, `faq` and `other`.
7. Create separate FAQ and order agents.
8. Define LangGraph nodes.
9. Configure START, END and conditional edges.
10. Compile and visualize the workflow.
11. Test all three routing paths.
12. Display streaming updates and run an interactive chat.

### Sample Test Cases

| Customer Message | Expected Intent |
|---|---|
| How much is a screen replacement? | FAQ |
| I want to book a battery replacement. | Order |
| Hello, how are you? | Other |
| What is your repair warranty? | FAQ |
| I want to repair my laptop. | Order |

### Expected Results
- Customer messages are classified into the correct intent categories.
- FAQ questions are handled by the FAQ agent.
- Repair requests are handled by the order agent.
- Greetings and unrelated messages receive a general response.
- The LangGraph workflow is visualized.
- Streaming displays the execution updates of individual nodes.

### Learning Outcomes
Through this task, I learned how to:
- Design structured AI workflows.
- Route messages using intent classification.
- Build LangGraph applications using nodes and edges.
- Integrate focused agents into a workflow.
- Visualize and debug graph execution.
- Reuse existing tools and knowledge bases from previous tasks.

### Security
The Groq API key is accessed through Google Colab Secrets using the key name `GROQ_API_KEY`. API credentials should never be committed to GitHub.

### Project Structure

```text
Roll_Number_DriveReady_OPC_2026/
│
├── Day-1/
├── Day-2/
├── Day-3/
├── Day-4/
├── Day-5/
│
└── Day-6/
    ├── task.py
    └── README.md
```

### Conclusion
Day 6 successfully extends the ByteFix Electronics Repair assistant into a multi-path workflow using LangGraph. It demonstrates how an intent classifier, specialized agents, shared state and conditional routing can work together to handle different customer requests efficiently.
