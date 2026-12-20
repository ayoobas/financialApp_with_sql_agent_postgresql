# 💰 AI-Powered Financial Analysis and SQL Agent Application

An intelligent Financial Analysis and Business Intelligence application developed using LangChain, OpenAI, SQL Agent, FastAPI, and PostgreSQL.

The application enables account holders to interact with their financial accounts using natural language, allowing them to retrieve account information, transaction records, and financial insights without writing SQL queries.

It also enables authorized stakeholders to analyze financial transactions, monitor financial activities, and generate reports through natural language instructions.

The application leverages an intelligent SQL Agent integrated with OpenAI, database tools, and prompt engineering to dynamically generate and execute SQL queries against a PostgreSQL database. Retrieved information can be presented as natural language responses, structured tables, and graphical visualizations.

The application was deployed on AWS EC2 with Amazon RDS for cloud-based PostgreSQL database management.

## 🚀 Features

- AI-powered financial analysis
- Natural language to SQL query generation
- LangChain SQL Agent implementation
- OpenAI LLM integration
- Intelligent database tool selection
- PostgreSQL database integration
- Account information retrieval
- Financial transaction analysis
- Automated financial reporting
- Dynamic graphical visualization
- Tabular data presentation
- Prompt engineering
- FastAPI REST API integration
- AWS EC2 application deployment
- Amazon RDS database hosting

## 🎯 Project Objectives

- Enable account holders to query financial records using natural language.
- Eliminate the need for technical SQL knowledge.
- Automate financial data retrieval and analysis.
- Provide stakeholders with accessible financial insights.
- Generate financial reports and graphical visualizations.
- Improve financial decision-making and operational efficiency.
- Demonstrate the practical application of Agentic AI in financial services.

## 🏗️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Backend development |
| LangChain | AI agent development and orchestration |
| SQL Agent | Natural language to SQL query generation |
| OpenAI | Large Language Model integration |
| SQLDatabaseToolkit | Intelligent database tool integration |
| PostgreSQL | Financial data storage |
| SQLAlchemy | Database connectivity |
| Prompt Engineering | Agent behavior and query optimization |
| Pandas | Financial data processing |
| FastAPI | Backend and REST API development |
| Docker | Application containerization |
| AWS EC2 | Cloud application hosting |
| Amazon RDS | Cloud PostgreSQL database hosting |
| Nginx | Reverse proxy |
| GitHub | Source code management |

## 🧠 Intelligent SQL Agent

The application implements a LangChain SQL Agent that translates natural language instructions into SQL queries and retrieves relevant financial information from PostgreSQL.

The agent combines Large Language Model capabilities with database tools to understand financial questions, inspect database schemas, generate appropriate SQL queries, and interpret retrieved results.

### SQL Agent Responsibilities

- Understand natural language financial inquiries.
- Identify relevant database tables and columns.
- Dynamically generate SQL queries.
- Validate and execute database queries.
- Retrieve relevant financial records.
- Analyze financial transactions.
- Generate human-readable responses.
- Present financial information in tables and graphs when required.

## 🛠️ SQL Agent Implementation

### PostgreSQL Database Connection

```python
import os

from dotenv import load_dotenv
from langchain_community.utilities import SQLDatabase

load_dotenv()

db = SQLDatabase.from_uri(
    os.environ["DATABASE_URL"]
)
```

### Initialize OpenAI

```python
from langchain_openai import ChatOpenAI

llm = ChatOpenAI(
    model=os.environ["OPENAI_MODEL"],
    temperature=0
)
```

### Initialize SQL Database Toolkit

```python
from langchain_community.agent_toolkits import (
    SQLDatabaseToolkit
)

toolkit = SQLDatabaseToolkit(
    db=db,
    llm=llm
)

tools = toolkit.get_tools()
```

### SQL Agent Tools

| Tool | Responsibility |
|---|---|
| sql_db_list_tables | Retrieves available database tables |
| sql_db_schema | Retrieves table schemas and column information |
| sql_db_query_checker | Reviews generated SQL queries |
| sql_db_query | Executes SQL queries and retrieves results |

### Create the SQL Agent

```python
from langchain_community.agent_toolkits import (
    create_sql_agent
)

agent = create_sql_agent(
    llm=llm,
    toolkit=toolkit,
    agent_type="tool-calling",
    verbose=True
)
```

### Execute a Financial Query

```python
response = agent.invoke(
    {
        "input": (
            "Show the total financial transactions "
            "recorded this month."
        )
    }
)

print(response["output"])
```

## 📝 Prompt Engineering

Prompt engineering is utilized to guide the SQL Agent in generating relevant SQL queries and professional financial responses.

```python
SYSTEM_PROMPT = """
You are a professional financial analysis assistant.

Your responsibility is to retrieve and analyze
financial information from a PostgreSQL database.

Use the available SQL tools to answer questions.

Follow these guidelines:

- Generate only read-only SQL queries.
- Inspect relevant database schemas before querying.
- Retrieve only authorized financial information.
- Do not invent financial records.
- Provide accurate and concise financial responses.
- Present transaction records in tables when required.
- Generate appropriate visualization data when requested.
- Explain financial results in human-readable language.
- Clearly state when information is unavailable.
"""
```

The prompt guides the agent's behavior, while database permissions and application-level authorization must enforce financial data access restrictions.

## 🗄️ PostgreSQL Database Integration

PostgreSQL serves as the relational database for storing financial account information and transaction records.

### Database Responsibilities

- Account holder information
- Account details
- Financial transaction records
- Credit and debit transactions
- Transaction dates
- Account balances
- Financial reporting data

The SQL Agent dynamically interacts with relevant database tables based on the user's natural language request.

## 👥 Application Users

### Account Holders

Account holders can interact with their authorized financial records using natural language.

Example inquiries:

- What is my current account balance?
- Show my recent transactions.
- How much did I spend this month?
- Display my deposits for the last three months.
- Show my total withdrawals this year.
- Plot a graph of my monthly expenditure.

### Financial Stakeholders

Authorized stakeholders can retrieve and analyze financial information without writing SQL queries.

Example inquiries:

- What is the total value of transactions this month?
- Show total deposits and withdrawals.
- Display monthly financial transaction records.
- Compare financial transactions across different months.
- Plot a graph showing monthly transaction trends.
- Generate a summary of financial activities.
- Identify accounts with the highest transaction volumes.

## 📊 Financial Data Visualization

The application supports graphical visualization of financial information based on natural language requests.

Retrieved financial records can be processed and transformed into meaningful visualizations.

### Supported Visualization Examples

- Bar charts for financial comparisons
- Line charts for transaction trends
- Pie charts for financial distributions
- Monthly income and expenditure analysis
- Deposit and withdrawal comparisons
- Account balance trends

### Example User Request

```text
Plot a graph comparing monthly deposits
and withdrawals for the last six months.
```

The application retrieves the relevant financial information from PostgreSQL and presents it graphically for easier interpretation.

## 📋 Tabular Data Presentation

Financial transaction records can also be presented in structured tables when requested.

### Example User Request

```text
Display my recent financial transactions in a table.
```

### Example Output

| Date | Transaction Type | Amount (₦) |
|---|---|---:|
| 2026-12-01 | Deposit | 250,000 |
| 2026-12-03 | Withdrawal | 35,000 |
| 2026-12-05 | Transfer | 50,000 |
| 2026-12-08 | Deposit | 150,000 |
| 2026-12-10 | Withdrawal | 25,000 |

The table contains illustrative financial records.

This functionality enables account holders and stakeholders to interpret financial information without manually querying or processing database records.

## 🌐 FastAPI Integration

FastAPI provides the backend infrastructure for interacting with the intelligent SQL Agent and supporting third-party application integration.

### Backend Responsibilities

- Receive natural language financial inquiries.
- Execute SQL Agent workflows.
- Retrieve financial information from PostgreSQL.
- Process AI-generated responses.
- Return financial analysis results.
- Support tabular and graphical data presentation.
- Provide REST API services.

### Example API Implementation

```python
from fastapi import FastAPI
from pydantic import BaseModel

app = FastAPI(
    title="AI Financial Analysis API"
)


class FinancialRequest(BaseModel):

    question: str


@app.post("/api/v1/ask")
def financial_analysis(request: FinancialRequest):

    response = agent.invoke(
        {
            "input": request.question
        }
    )

    return {
        "response": response["output"]
    }
```

This simplified example requires authentication and account-level authorization before being exposed to users.

## 🔄 Application Workflow

1. An account holder or stakeholder submits a natural language financial inquiry.
2. FastAPI receives the request.
3. The SQL Agent interprets the user's financial question.
4. The agent selects appropriate database tools.
5. Relevant PostgreSQL tables and schemas are identified.
6. The LLM generates an appropriate SQL query.
7. The query is checked and executed within authorized database permissions.
8. Relevant financial records are retrieved.
9. The LLM analyzes and interprets the retrieved information.
10. Results are presented as natural language responses, tables, or graphs.

## 🏛️ System Architecture

```text
        Account Holders / Stakeholders
                      │
                      ▼
            Natural Language Query
                      │
                      ▼
               FastAPI Backend
                      │
                      ▼
             LangChain SQL Agent
                      │
         ┌────────────┼────────────┐
         ▼            ▼            ▼
     OpenAI LLM    Prompt       SQL Tools
                                   │
                                   ▼
                          SQL Query Generation
                                   │
                                   ▼
                            Query Validation
                                   │
                                   ▼
                         PostgreSQL / AWS RDS
                                   │
                                   ▼
                         Financial Data Retrieval
                                   │
                                   ▼
                          Financial Data Analysis
                                   │
              ┌────────────────────┼──────────────────┐
              ▼                    ▼                  ▼
       Natural Language      Data Tables        Graphical
          Responses                            Visualization
```

## ☁️ AWS Cloud Deployment

The application was deployed on Amazon Web Services using AWS EC2 and Amazon RDS.

### Deployment Technologies

| Technology | Responsibility |
|---|---|
| AWS EC2 | Hosting the financial application |
| Amazon RDS | Managed PostgreSQL database |
| Docker | Application containerization |
| FastAPI | Application API services |
| Uvicorn | ASGI application server |
| Nginx | Reverse proxy and request routing |

### Cloud Deployment Architecture

```text
              Users / Client Applications
                          │
                          ▼
                    Public Domain
                          │
                          ▼
                 AWS EC2 Instance
                          │
                          ▼
                        Nginx
                          │
                          ▼
                   Docker Container
                          │
                          ▼
                  FastAPI Application
                          │
                          ▼
                  LangChain SQL Agent
                          │
             ┌────────────┴────────────┐
             ▼                         ▼
         OpenAI API               Amazon RDS
                                  PostgreSQL
```

Amazon RDS provides managed relational database infrastructure, while AWS EC2 hosts the financial application and its API services.

## 📁 Project Structure

```text
financialApp_with_sql_agent_postgres/
│
├── main.py
├── requirements.txt
├── Dockerfile
├── .dockerignore
├── .env.example
├── .gitignore
├── README.md
│
├── agents/
│   └── sql_agent.py
│
├── database/
│   └── connection.py
│
├── prompts/
│   └── system_prompt.py
│
├── services/
│   ├── financial_analysis.py
│   ├── visualization.py
│   └── report_generator.py
│
├── templates/
├── static/
└── tests/
```

## ⚙️ Installation and Configuration

### Clone the Repository

```bash
git clone https://github.com/yourusername/financialApp_with_sql_agent_postgres.git

cd financialApp_with_sql_agent_postgres
```

### Create a Virtual Environment

```bash
python -m venv env
```

Activate the environment on Windows:

```powershell
.\env\Scripts\Activate.ps1
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

### Configure Environment Variables

Create a `.env` file in the project directory.

```env
OPENAI_API_KEY=your_openai_api_key

OPENAI_MODEL=your_openai_model

DATABASE_URL=postgresql+psycopg://username:password@localhost:5432/financial_db
```

For AWS deployment, replace the local database host with the Amazon RDS endpoint.

### Run the Application

```bash
python -m uvicorn main:app --reload
```

### API Documentation

```text
http://127.0.0.1:8000/docs
```

## 🐳 Docker Deployment

Build the Docker image:

```bash
docker build -t financial-sql-agent .
```

Run the Docker container:

```bash
docker run -d \
  --name financial-app \
  --env-file .env \
  -p 8000:8000 \
  financial-sql-agent
```

View application logs:

```bash
docker logs -f financial-app
```

## 🛡️ Security Considerations

Financial applications require strict data protection and database access controls.

Recommended security measures include:

- Account holder authentication and authorization.
- Role-based access control for stakeholders.
- Account-level financial data isolation.
- Read-only PostgreSQL database permissions.
- Database-enforced row-level security where appropriate.
- SQL query validation.
- Protection against prompt injection.
- Secure OpenAI API key management.
- AWS security group configuration.
- Restricted Amazon RDS database access.
- HTTPS communication.
- Financial data encryption.
- Database query auditing.
- Confidential financial information protection.

The SQL Agent should never be permitted to execute unauthorized financial transactions or modify account records.

## 📈 Business Benefits

- Eliminates the need for technical SQL knowledge.
- Simplifies access to financial information.
- Automates repetitive database querying.
- Improves financial reporting efficiency.
- Enables intelligent financial transaction analysis.
- Supports data-driven financial decision-making.
- Improves accessibility to financial records.
- Reduces manual financial data processing.
- Provides meaningful graphical financial insights.
- Supports enterprise financial intelligence and automation.

## 🏆 Project Achievements

- Developed an AI-powered financial analysis and business intelligence application.
- Implemented an intelligent LangChain SQL Agent for natural language database querying.
- Integrated OpenAI, PostgreSQL, database tools, and prompt engineering.
- Enabled account holders and stakeholders to retrieve financial information without writing SQL queries.
- Implemented automated financial analysis, tabular reporting, and graphical visualization.
- Reduced manual database querying time by 40% and financial reporting time by 30%, based on reported project results.
- Developed REST API services using FastAPI.
- Containerized the application using Docker.
- Deployed the application on AWS EC2 with Amazon RDS for PostgreSQL database management.

## 👨‍💻 Author

**AI/ML Engineer & Django Developer**

Specializing in Agentic AI, Generative AI, Large Language Models, LangChain, LangGraph, RAG, SQL Agents, Machine Learning, Django, FastAPI, PostgreSQL, Docker, AWS, and intelligent business process automation.

**GitHub:** https://github.com/ayoobas

## 📌 Conclusion

The AI-Powered Financial Analysis and SQL Agent Application demonstrates the practical application of Agentic AI, Large Language Models, intelligent tool calling, and natural language database querying in financial services.

By integrating LangChain, OpenAI, PostgreSQL, FastAPI, Docker, AWS EC2, and Amazon RDS, the application provides an intelligent financial platform that simplifies database interaction, automates financial reporting, and supports data-driven decision-making through natural language responses, structured tables, and graphical visualizations.