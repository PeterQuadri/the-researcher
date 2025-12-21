# 🕵️ The Researcher

**The Researcher** is an intelligent, autonomous research agent powered by [LangGraph](https://langchain-ai.github.io/langgraph/) and [Groq](https://groq.com/). It automates the process of researching complex topics and generating comprehensive reports.

## 🌟 Features

*   **Multi-Agent Workflow**: Utilizes a specialized **Researcher** agent to gather data and a **Writer** agent to synthesize information.
*   **Live Web Research**: Powered by [Tavily Search](https://tavily.com/) to find real-time, accurate information.
*   **Lightning Fast**: Uses Groq's high-speed inference engine (Llama 3 models) for near-instant responses.
*   **Math Capabilities**: Integrated calculator tool for on-the-fly quantitative analysis.
*   **Professional Reports**: Automatically generates and saves detailed reports in **.docx** format.
*   **Robust & Resilient**: Implements retry policies and robust error handling for API calls.

## 🛠️ Tech Stack

*   **Language**: Python 3.10+
*   **Orchestration**: LangGraph, LangChain
*   **LLM Provider**: Groq (Llama 3)
*   **Tools**: Tavily (Search), Python-docx (Reporting)
*   **Environment Management**: python-dotenv

## 🚀 Getting Started

### Prerequisites

Ensure you have Python installed. It is recommended to use a virtual environment.

### Installation

1.  **Clone the repository**:
    ```bash
    git clone <repository-url>
    cd the-researcher
    ```

2.  **Set up Virtual Environment**:
    ```bash
    python -m venv venv
    # Windows
    .\venv\Scripts\activate
    # Mac/Linux
    source venv/bin/activate
    ```

3.  **Install Dependencies**:
    ```bash
    pip install -r requirements.txt
    ```

4.  **Configure Environment**:
    Create a `.env` file in the root directory and add your API keys:
    ```env
    GROQ_API_KEY=gsk_...
    TAVILY_API_KEY=tvly-...
    ```
    > You can customize the model in `config.py`.

### Usage

Run the main application script:

```bash
python main.py
```

1.  Enter your research topic when prompted (e.g., *"Quantum Computing advances in 2024"*).
2.  Watch the agent perform live research, calculations, and analysis.
3.  Once finished, find your report (e.g., `quantum_computing_advances_in_2024.docx`) in the project directory.

## 🧩 Project Structure

*   `main.py`: Entry point of the application. Handles user input and streaming output.
*   `workflows/research_flow.py`: Defines the LangGraph workflow, nodes, and edges.
*   `agents/`: Contains agent definitions (`researcher.py`, `writer.py`).
*   `tools/`: Custom tools for search, file operations, and calculation.
*   `config.py`: Central configuration for models and API keys.

## 🤝 Contributing

Contributions are welcome! Please feel free to open issues or submit pull requests.
