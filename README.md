<h1 align='center'>Text2SQL Multi-Agent with Guardrails & Hallucination Detection</h1>
<div align='center'>A text-to-sql multi-agent system with guardrails preventing destructive operations and hallucination detection</div>

<h2>Project Architecture</h2>

<h2>Project Introduction</h2>

- A text-to-SQL application is one of the most sought-after LLM applications for companies across industries, but getting it right is still a challenge for most developers.
- Writing SQL queries requires technical competency; therefore, employees from non-technical domains would need help accessing information on data for business operations.
- Having a production-ready text-to-SQL application with guardrails and hallucination detections can improve day-to-day operation efficiency, allowing access for business stakeholders, management team, marketing team, and decision makers to data a lot faster, without the needs to wait for a technical middleman's intervention. 

<h2>Tech Stack</h2>

| Component | Tool/ Library |
| :--- | :--- |
| Language | Python 3.11+ |
| LLM |  |
| Agent Framework | CrewAI |
| Database | PostgreSQL |
| Schema Extraction | SQLAlchemy |
| API | FastAPI |
| Containerization | Docker |

<h2>Phase 1: Building the Schema-Aware Prompt Engine</h2>

- Auto-extract the database schema with SQLAlchemy to serve as the context for the LLM to write SQL.
- Dynamic prompt constructor that includes 5 few-shot examples of question-to-SQL pairs specific to the database schema.
- Implementing the schema filtering by building a lightweight relevance filter: embedding the user question and table/column descriptions, and including only the tables above a similarity threshold. (this provides control over large databases)
- Ambiguity handling by listing multiple possible interpretations that map to the user's question, and returning a structured clarification instead of guessing. 

<h2>Phase 2: Integrating a Middleware Safety Layer as Guardrails</h2>

- Building function calling to ensure the LLM returns a structured output: SQL query, natural-language explanation, a confidence score, a list of tables and columns accessed.
- Ensuring the LLM validates the SQL syntax before executing using sqlparse.
- Implementing guardrail middleware to block destructive instructions: block all DDL (CREATE, ALTER, DROP), block all DML writes (INSERT, UPDATE, DELETE), enforce a row limit, reject queries with subqueries deeper than 3 levels, and block queries estimated to scan more than N rows using EXPLAIN. (each rule is configurable and logged)
- Implement query sandboxing by allowing generated queries in a read-only transaction that rolls back automatically. An extra layer to the defence in case the guardrail layer misses something.
- Building the execution layer that runs the validated SQL, captures results as a dataframe, and packages the response with raw results, execution time, rows returned, and the EXPLAIN plan. Logging everything for auditability.

<h2>Phase 3: Hallucination Detection System</h2>

- Implement a SQL-to-question verification block and score the alignment.
- Flag low-confidence translations.
- Performing basic sanity checks and flagging anomalies with specific explanations.
- Building a multi-query validation layer that generates two different SQL approaches independently for complex questions. This allows for monitoring of discrepancies in responses and indication of a strong correctness signal.
- Confidence scoring system that combines signals into a single confidence score. 

<h2>Phase 4: Query Interface and Evaluation Suite</h2>

- Building the API endpoint.
- A Streamlit frontend.
- Building a feedback loop that lets users mark results as correct or incorrect. Using the incorrect results as new test cases for the eval suite. Correct results become the new few-shot examples that improve future generation.

<h2>Phase 5: The Evaluation Suite</h2>

- Creating a golden query dataset that includes 50+ natural language questions with the verified correct SQL and expected results.
- Run automated evals that measure: SQL exact match, execution match, hallucination detection rate, and guardrail effectiveness.
- Containerize and document.

<h2>Project Summary & Reflections</h2>
