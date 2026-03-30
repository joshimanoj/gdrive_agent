# gdrive_agent

AI agent that connects to Google Drive, fetches documents, and generates intelligent summaries using LLMs.

## Features

- **Google Drive Integration**: Authenticate and fetch documents directly from Google Drive
- **AI-Powered Summarization**: Automatically summarize document content using language models
- **Agentic Architecture**: Built with Chainlit and MCP (Model Context Protocol) for tool-use capabilities

## Tech Stack

- Python
- Chainlit
- MCP (Model Context Protocol)
- Google Drive API

## Setup

1. Install dependencies: `pip install -r requirements.txt`
2. Configure Google Drive authentication credentials
3. Run: `chainlit run drive_mcp_agent.py`
