# SQL Server AI Agent

An AI\-powered SQL Server analytics assistant built using LangChain, OpenAI, SQLAlchemy, and Streamlit.

The agent converts natural language questions into SQL Server queries, executes them against a SQL Server database, and returns business\-friendly answers.

## Output Preview

<img width="642" height="660" alt="1" src="https://github.com/user-attachments/assets/a27f3062-5f01-4672-93e6-1b922cf438e8" />

<img width="570" height="573" alt="2" src="https://github.com/user-attachments/assets/cf2611b2-446e-41e5-a5d8-d758afe697a4" />

<img width="1141" height="375" alt="3" src="https://github.com/user-attachments/assets/78f14aad-8a7c-466a-8e0e-c663d7dd2d8d" />

<img width="514" height="654" alt="4" src="https://github.com/user-attachments/assets/893df76a-867e-42df-9a64-870456cb7cf6" />

<img width="1038" height="385" alt="5" src="https://github.com/user-attachments/assets/fd06d8d8-2a2a-4068-9de3-f7a9c001e18b" />

## Features

- Natural language to SQL
- SQL Server integration using SQLAlchemy and PyODBC
- Semantic model driven query generation
- Streamlit chat interface
- Persistent chat history
- Tool\-calling agent architecture
- Business\-oriented analytics responses

## Tech Stack

- Python
- LangChain
- OpenAI GPT\-4.1 Mini
- SQLAlchemy
- SQL Server
- PyODBC
- Streamlit
- Python Dotenv

## Project Structure

sql\-server\-ai\-agent/

│

├── docs/

│   └── semantic\_model.md

│

├── agent\_tools.py

├── app.py

├── streamlit\_app.py

├── requirements.txt

├── README.md

└── .gitignore

## Setup

### 1\. Clone the repository

git clone [https://github.com/rishi71095/sql\-server\-ai\-agent.git](https://github.com/rishi71095/sql-server-ai-agent.git)

cd sql\-server\-ai\-agent

### 2\. Create a virtual environment

python \-m venv venv

### 3\. Activate the virtual environment

Windows PowerShell

.\\venv\\Scripts\\Activate.ps1

### 4\. Install dependencies

pip install \-r requirements.txt

### 5\. Configure environment variables

Create a .env file:

OPENAI\_API\_KEY=your\_openai\_api\_key

SQL\_DRIVER=ODBC Driver 17 for SQL Server

SQL\_SERVER=localhost\\SQLEXPRESS

SQL\_DATABASE=your\_database

SQL\_TRUSTED\_CONNECTION=yes

SQL\_TRUST\_SERVER\_CERTIFICATE=yes

## Running the Console Agent

python app.py

## Running the Streamlit Application

python \-m streamlit run streamlit\_app.py

## Sample Questions

- Rank employees by total sales performance.
- Who are the top 5 employees by sales?
- Show customer purchasing trends in the latest 6 months.
- Which customers have consistently increased their purchases over time?
- What is the average order value?
- Which year experienced the largest increase in sales compared to the previous year?
- Show yearly sales trends.
- What are the highest value orders?

## Semantic Layer

The agent uses a semantic model stored in docs/semantic\_model.md to guide query generation and route business questions to the appropriate views.

Semantic views include:

- Sales.OrderValues
- Sales.EmpOrders
- Sales.CustOrders
- Sales.OrderTotalsByYear

## License

MIT

