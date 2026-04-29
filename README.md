# Pizza Agentic System

An end-to-end agentic pizza ordering system built with LangGraph, LangSmith, FastAPI, Redis, and PostgreSQL.

## Overview

This project demonstrates how to build a production-grade agentic system for pizza ordering. It features:

- **LangGraph State Machine**: Orchestrator with sub-agents for handling pizza orders
- **Service Layer**: Clean business logic separation
- **Idempotency**: Ensures reliable writes and prevents duplicates
- **Redis Integration**: For cart and session state management
- **Observability**: Spans, traces, and quality signals with LangSmith
- **Retry Mechanisms**: With budget tracking for robust operations

## Getting Started

### Prerequisites

- Python 3.8+
- Redis server
- PostgreSQL database
- Anthropic API key (for Claude)
- LangSmith API key (optional, for observability)

### Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/yourusername/pizza-agentic-system.git
   cd pizza-agentic-system
   ```

2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

   Or install manually:
   ```bash
   pip install langgraph langchain-anthropic langchain-core langsmith redis opentelemetry-sdk opentelemetry-api pydantic python-dotenv asyncio nest_asyncio
   ```

3. Set up environment variables:
   Create a `.env` file with:
   ```
   ANTHROPIC_API_KEY=your_anthropic_key
   LANGCHAIN_API_KEY=your_langsmith_key
   REDIS_URL=redis://localhost:6379
   DATABASE_URL=postgresql://user:password@localhost/pizza_db
   ```

### Usage

1. Start Redis and PostgreSQL services
2. Run the Jupyter notebook:
   ```bash
   jupyter notebook pizza_agentic_system.ipynb
   ```
3. Execute cells in order to build and test the system

## Architecture

The system consists of:
- **Orchestrator Agent**: Manages the overall pizza ordering workflow
- **Sub-agents**: Handle specific tasks like menu selection, customization, and checkout
- **State Management**: Redis for session data, PostgreSQL for persistent storage
- **API Layer**: FastAPI for external integrations
- **Observability**: LangSmith for tracing and monitoring

## Features

- Multi-agent conversation handling
- Pizza customization with various toppings and sizes
- Cart management with persistence
- Order processing with idempotency
- Error handling and retry logic
- Comprehensive logging and tracing

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Run tests
5. Submit a pull request

## License

MIT License - see LICENSE file for details