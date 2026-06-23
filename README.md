# 🐙 Repository Management Assistant

A **Streamlit-powered dashboard** that enables users to query, audit, and analyze GitHub repositories using natural language commands.
The application leverages the **Model Context Protocol (MCP)** to interface directly with GitHub's APIs and uses **OpenAI** for intelligent query interpretation.

---

## 🚀 Features

* **Natural Language Queries**
  Ask questions about repositories in simple English.

* **Repository Analysis**
  Inspect:

  * Active issues
  * Pull requests
  * Files
  * Recent commits

* **MCP Integration**
  Securely connects to GitHub using the official MCP server.

* **AI-Powered Insights (OpenAI)**
  Converts user queries into actionable API calls.

* **Structured Outputs**
  Clean markdown tables for:

  * Metrics
  * Code insights
  * Activity summaries

---

## 🛠️ System Setup

### ✅ Prerequisites

* **Python 3.8+**
* **Node.js** (required for MCP server)
* **OpenAI API Key**
* **GitHub Personal Access Token**

---

## 📦 Installation

1. Navigate to the project folder:

   ```bash
   cd mcp_integrations_agents/github_mcp_agent
   ```

2. Install dependencies:

   ```bash
   pip install -r requirements.txt
   ```

3. Verify Node.js installation:

   ```bash
   node --version
   ```

---

## 🔑 API Keys Setup

### OpenAI API Key

* Get your key from: https://platform.openai.com/api-keys

### GitHub Token

* Generate from: https://github.com/settings/tokens
* Required scope:

  * `repo`

---

## ▶️ Running the Application

Start the Streamlit dashboard:

```bash
streamlit run github_agent.py
```

---

## 💻 Using the Dashboard

1. Enter:

   * OpenAI API Key
   * GitHub Token

2. Provide repository name:

   ```
   owner/repo
   ```

   Example:

   ```
   psf/requests
   ```

3. Choose:

   * Predefined query
     OR
   * Custom natural language query

4. Click **Run Query**

---

## 🧠 Sample Prompts

### 🔍 Issue Analysis

* Find issues with specific labels
* Show most discussed issues

### 🔀 Pull Requests

* List PRs awaiting review
* Fetch recently merged PRs

### 📊 Code Insights

* Analyze repository health
* Show contributor activity trends
* Identify frequently modified files

---

## ⚙️ Tech Stack

* **Frontend**: Streamlit
* **Backend**: Python
* **AI Engine**: OpenAI API
* **Protocol Layer**: MCP (Model Context Protocol)
* **Data Source**: GitHub API

---

## 📌 Notes

* Ensure your GitHub token has proper permissions.
* Keep your API keys secure.
* MCP server must be running properly for full functionality.

---

## 🧩 Future Enhancements

* Advanced visual analytics
* Multi-repo comparison
* Real-time notifications
* CI/CD integration insights

---

## 🤝 Contributing

Feel free to fork, improve, and submit PRs 🚀

---

## 📄 License

This project is open-source and available under the MIT License.
