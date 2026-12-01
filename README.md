# Python for AI

My learning path through the Python AI and backend ecosystem: one folder per library or topic, from
NumPy basics to AI agents, MCP servers and end-to-end ML projects.

Most projects use [uv](https://docs.astral.sh/uv/) (`pyproject.toml` + `uv.lock`). To run one:

```bash
cd PyTorch/Digit_Recognition
uv sync
uv run main.py
```

Projects that call an LLM read `OPENAI_API_KEY` from a `.env` file. Datasets (`*.csv`, `data/`) are not committed.

## Highlights

| Project | What it does |
|---|---|
| [Full ML Churn Project](./Machine_Learning/Full_ML_Churn_Project/) | End-to-end customer churn pipeline: data validation (Great Expectations), feature engineering, XGBoost/LightGBM with Optuna tuning, MLflow tracking, FastAPI + Gradio serving, Docker and GitHub Actions CI |
| [Fitness Tracker](./Machine_Learning/Fitness_Tracker/) | Classifies barbell exercises (bench, squat, row, OHP, deadlift) and counts reps from accelerometer and gyroscope data: outlier removal, temporal/frequency features, model comparison |
| [Full FastAPI Project](./FastAPI/Full_FastAPI_Project/) | Personal finance API with users, wallets and income/expense operations: SQLAlchemy, versioned routers, auth dependencies, pytest |
| [RAG with LanceDB + Docling](./AI_Agents/Using_Lancedb_Docling/) | Document extraction (Docling), chunking, embeddings in LanceDB, semantic search and a Streamlit chat |
| [MCP + OpenAI](./Model_Context_Protocol/OpenAI_Integration/) | An MCP server whose tools are called by an OpenAI model through a custom client |

## Contents

### AI agents and LLMs
- [AI_Agents/First_AI_Agents](./AI_Agents/First_AI_Agents/): agent patterns with the OpenAI API: tool calling, retrieval, routing, parallelization, structured output, a calendar assistant
- [AI_Agents/AI_RAG](./AI_Agents/AI_RAG/): agents with Pydantic AI: tools, streaming, structured output, searching a local notes folder
- [AI_Agents/Using_Lancedb_Docling](./AI_Agents/Using_Lancedb_Docling/): full RAG pipeline (see Highlights)
- [LangChain/First_Project](./LangChain/First_Project/): a LangChain agent with tools (e.g. live weather from wttr.in)
- [LangGraph/First_Project](./LangGraph/First_Project/): a LangGraph state graph that classifies messages and routes them to different agents
- [Hackathon_Tutorial](./Hackathon_Tutorial/): a rule-based conversational assistant with intent detection and conversation context

### Model Context Protocol (MCP)
- [First_Project_MCP](./Model_Context_Protocol/First_Project_MCP/): a first MCP server with a calculator tool, stdio and SSE clients
- [MCP_Start (1 try)](./Model_Context_Protocol/MCP_Start%20(1%20try)/) and [MCP_Continue (2 try)](./Model_Context_Protocol/MCP_Continue%20(2%20try)/): early experiments
- [MCP_Learning](./Model_Context_Protocol/MCP_Learning/): basics, OpenAI integration and running with Docker in one place
- [MCP_Functions](./Model_Context_Protocol/MCP_Functions/): plain OpenAI function calling, for comparison with MCP
- [MCP_with_Docker](./Model_Context_Protocol/MCP_with_Docker/): an MCP server running in a container
- [OpenAI_Integration](./Model_Context_Protocol/OpenAI_Integration/): see Highlights

### Machine learning
- [Full_ML_Churn_Project](./Machine_Learning/Full_ML_Churn_Project/) and [Fitness_Tracker](./Machine_Learning/Fitness_Tracker/): see Highlights
- [House_Price_Prediction](./Machine_Learning/House_Price_Prediction/): California housing prices with linear regression and random forest
- [Flight_Price_Prediction](./Machine_Learning/Flight_Price_Prediction/): flight ticket prices with a random forest regressor (R², MAE, RMSE)
- [Income_Prediction](./Machine_Learning/Income_Prediction/): predicts whether income exceeds $50K (Adult census dataset) with a random forest
- [Comparison_Sklearn_PyTorch](./Machine_Learning/Comparison_Sklearn_PyTorch/): the same housing regression solved with scikit-learn models
- [Scikit_Learn](./Scikit_Learn/): KNN, logistic regression and random forests on Iris, Breast Cancer and MNIST

### Deep learning
- [PyTorch/First_Project](./PyTorch/First_Project/): autograd basics and a binary classifier on the Breast Cancer dataset
- [PyTorch/Digit_Recognition](./PyTorch/Digit_Recognition/): a CNN for MNIST handwritten digits
- [PyTorch/Pneumonia_Classifier](./PyTorch/Pneumonia_Classifier/): chest X-ray pneumonia classification with a custom `Dataset`
- [PyTorch/Stock_Price_Prediction](./PyTorch/Stock_Price_Prediction/): an LSTM forecasting stock prices from Yahoo Finance data
- [Tensorflow/First_Project](./Tensorflow/First_Project/): Keras `Sequential` models for regression and classification

### Data and databases
- [NumPy/Advanced](./NumPy/Advanced/), [Pandas](./Pandas/), [Matplotlib](./Matplotlib/): core data-science library practice
- [Weather_Analyzer](./Weather_Analyzer/): fetches weather data from an API and plots it
- [Sales_Analysis](./Sales_Analysis/): a small pandas sales report
- [PostgreSQL/First_Project](./PostgreSQL/First_Project/): working with PostgreSQL from Python via psycopg2
- [Vector_Databases/PostgreSQL_Vector](./Vector_Databases/PostgreSQL_Vector/): embeddings stored and searched with pgvector + LangChain
- [ChromaDB/Using_Chroma](./ChromaDB/Using_Chroma/): a vector store with ChromaDB and OpenAI embeddings

### Backend and tooling
- [FastAPI/FastAPI_First_Project](./FastAPI/FastAPI_First_Project/): routers, Pydantic schemas and a test client
- [FastAPI/Full_FastAPI_Project](./FastAPI/Full_FastAPI_Project/): see Highlights
- [Pydantic/First_Pydantic_Project](./Pydantic/First_Pydantic_Project/): models, validation and type coercion
- [Celery/Professional_Task_Queues](./Celery/Professional_Task_Queues/): background task queues with Celery and Docker
- [Git](./Git/), [Hack](./Hack/), [PostgreSQL/High_Performance_RAG](./PostgreSQL/High_Performance_RAG/), [FastAPI/Tutorial_Hackathon](./FastAPI/Tutorial_Hackathon/): project stubs (setup only)
