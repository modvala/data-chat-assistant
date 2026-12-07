# Problem statement

## The problem

The non-technical Executives of a retail company must ask complex questions about sales and performance. Examples:

- "Why do the users in state X spend less than the users in state Y?"
- "Why did our churn rate increase last month?"
- "Create a report for Q1 with insights and action items for Q2."

The goal is a chat agent that answers these questions from the sales data. The agent has two sources:

- **The database**: a read-only SQL connection to the raw transaction data.
- **The Golden Bucket**: a store of "Trios" (Question → SQL query → Analyst report) that human experts made. This store is theoretical: no Trios are supplied.

The work has two parts: a production-ready high-level design (HLD) with a detailed technical explanation, and a prototype of the chat agent. The design must be easy to extend with new capabilities, for example charts, reports by email and web search for trends.

## Requirements

1. **Hybrid intelligence**: The agent uses the Golden Bucket to learn how analysts interpreted similar questions. It applies the same logic to new questions. The design tells how the bucket gets updates and how the agent finds the relevant Trios at query time.
2. **Safety and PII masking**: The agent answers only analysis questions and resists malicious users. The output never shows PII from the raw data. Each Executive analyzes only the data of the products that the Executive is responsible for.
3. **High-stakes oversight (destructive operations)**: The database is read-only, but the agent manages a "Saved Reports" library. The agent supports requests such as "Delete all reports mentioning Client X" and "Delete all the reports we made in this conversation". A delete needs a strict confirmation flow that does not break the user experience. An Executive can delete only the Executive's own reports.
4. **Continuous improvement (the learning loop)**:
    1. Executive level: the agent remembers preferences, for example tables or bullet points, the depth of the analysis, and charts or text. It learns them over time.
    2. System level: the agent learns from past interactions and improves.
5. **Resilience and graceful error handling**: The agent detects SQL errors and empty results and tries to correct itself before it stops. The user interface does not crash, and the costs do not grow without limit. The system continues to operate when an external API or service fails.
6. **Quality assurance**: The design tells how to evaluate the agent before deployment, how to check that a report answers the intent of the Executive, and how to evaluate the user experience.
7. **Observability**: The design tells how to know when the agent fails and why: the agent-level metrics and the support for deep-dive debugging of a conversation.
8. **Agility (persona management)**: The CEO changes the tone of the reports each week. A non-developer can change the agent instructions with no deployment.

## Deliverables

1. **Architecture diagrams** (Mermaid): the building blocks, services, compute and flows. Each infrastructure part, framework or data store has a name and a reason.
2. **Detailed technical explanation**:
    1. The reasons for the cloud services, LLM models and frameworks.
    2. The data flow between the components.
    3. Error handling and fallback strategies.
    4. Setup instructions and an example run.
    5. How the design solves each requirement.
3. **Working prototype**: a chat agent where an Executive asks data questions in plain language, discusses the results and, on request, gets a report with action items. The prototype implements requirements 2, 3, 5 and 7. The other requirements are design only.
4. A CLI chat interface.
5. The prototype runs on a different machine with clear setup instructions. Docker is optional.
6. A framework, with the reason for the selection.

## Data

- Dataset: `bigquery-public-data.thelook_ecommerce`
- Tables:
    - `orders`: customer orders
    - `order_items`: the items in each order
    - `products`: the product catalog
    - `users`: customer demographics

The BigQuery free tier gives 1 TB of query compute each month, which is sufficient.

## Expected capabilities

The agent makes and runs BigQuery SQL at run time. It can answer about:

- Customer behavior, for example top customers and total spend.
- Product performance, for example a comparison of product X and product Y and the reasons for the difference.
- Metrics over time, for example monthly revenue and revenue to date by product.
- The structure of the database: what data is available and what analysis it permits.
- Questions that need more than one query.

The preferred LLM is a recent Google Gemini model. The Gemini API free tier has low rate limits.

## Time box

The first version had a time box of 6–12 hours of work.
