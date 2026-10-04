# LLM Agent GyaanSetu — Browser-Based Multi-Tool Reasoning

**LLM Agent GyaanSetu** is a proof-of-concept (POC) browser application that demonstrates how an LLM-powered agent can combine natural-language reasoning with external tools, including web search, API workflows, and JavaScript execution.

Modern LLM agents are not limited to generating text. They can decide when to call tools, use tool outputs as context, and continue reasoning until a task is complete. This project demonstrates that workflow through a minimal, hackable user interface and a JavaScript-based agent core.

> **Note:** This is a proof of concept intended for experimentation and learning. Do not expose production API keys in client-side code or run untrusted JavaScript without proper isolation.

---

## Features

### Multi-Provider Model Picker

- Supports **AI Pipe Proxy API** as the default provider.
- Can be configured for OpenAI, Gemini, Claude, and other compatible providers.
- Includes a dynamic dropdown for switching between providers and models.

### Reasoning-Loop Agent

- Accepts user input and sends it to the selected LLM.
- Detects tool or function calls in the model response.
- Executes supported tools and sends their results back to the model.
- Repeats the process until the model provides a final response.
- Uses OpenAI-style tool/function calling for tool invocation.

### Supported Tools

- **Web Search Snippets** — Retrieves relevant public web information.
- **AI Pipe Proxy API** — Supports flexible AI workflows and API pipelines.
- **JavaScript Execution** — Runs JavaScript in an appropriately isolated sandboxed environment.

### UI and Debugging

- Bootstrap-based responsive interface.
- Chat-style conversation window.
- Settings panel for API-key and model configuration.
- Optional file-upload interface.
- Bootstrap alerts for user-friendly error messages.
- Tool-action logs and performance monitoring for debugging.

---

## Project Goal

The goal is to build a minimal browser-based agent that can:

1. Accept user input.
2. Query an LLM for reasoning and tool-selection decisions.
3. Dynamically invoke tools, such as search, API workflows, and code execution.
4. Send tool results back to the LLM.
5. Repeat the process until the LLM returns a final answer.

---

## Agent Logic

Conceptually, the agent follows this loop:

```python
messages = [user_input()]

while True:
    output, tool_calls = llm(messages, tools)

    if tool_calls:
        tool_results = [handle_tool_call(call) for call in tool_calls]
        messages.extend(tool_results)
    else:
        print("Agent:", output)
        break
```

The browser implementation follows the same pattern using asynchronous JavaScript and provider APIs.

---

## Getting Started

### Prerequisites

- A modern browser, such as Chrome, Edge, or Firefox.
- An API key for AI Pipe Proxy API, OpenAI, Gemini, Claude, or another supported provider.
- Internet access for model requests and web-search functionality.

### Installation

1. Clone or download this repository.

```bash
git clone <your-repository-url>
cd <your-project-folder>
```

2. Start a local development server.

```bash
python -m http.server 8000
```

3. Open the application in your browser:

```text
http://localhost:8000
```

> You can also open `index.html` directly in a browser for simple testing. However, using a local server is recommended for development because some browser features and API requests may be restricted when opening files directly.

### Configuration

1. Open the application.
2. Go to the **Settings** panel.
3. Select an LLM provider and model.
4. Enter the required API key.
5. Start chatting with the agent.

> **Important:** Do not commit API keys, tokens, or other secrets to GitHub. For a production application, store secrets on a backend server or use a secure key-management method.

---

## UI and Code Requirements

- **Model picker:** A provider/model dropdown built with `bootstrap-llm-provider`.
- **Agent loop:** An event-driven JavaScript loop for LLM-to-tool execution.
- **Error handling:** Errors are shown through Bootstrap alerts.
- **Minimalism first:** The codebase is designed to be simple, hackable, and easy to extend.

---

## Example Conversation

```text
User: Interview me to create a blog post.

Agent: Sure. What topic would you like the blog post to cover?

User: IBM.

Agent: I’ll search for reliable background information about IBM.
[Calls search("IBM")]

Agent: IBM is a multinational technology company founded in 1911.
What angle would you like for the blog post: company history, AI strategy, cloud services, or career opportunities?

User: Give me an outline.

Agent: Here is a suggested outline for the blog post:
1. Introduction to IBM
2. IBM’s history and major milestones
3. IBM’s role in enterprise technology
4. IBM Watson and artificial intelligence
5. IBM Cloud and hybrid-cloud strategy
6. Conclusion
```

---

## Deliverables

This project includes:

- An LLM chat interface.
- Web-search snippet retrieval.
- AI Pipe Proxy API integration.
- A JavaScript execution environment.
- OpenAI-style function/tool calling.
- Error handling and tool-action logging.
- A modular structure that can be extended with more tools.

---

## Project Structure

```text
├── index.html      # Frontend UI: chat interface and settings
├── agent.js        # Agent loop, provider integration, and tools
├── styles.css      # Application styles
└── README.md       # Project documentation
```

---

## Security Considerations

Because this is a browser-based POC, keep these limitations in mind:

- Do not hard-code API keys in `agent.js` or `index.html`.
- Do not commit API keys, tokens, or secrets to GitHub.
- Do not execute arbitrary user-generated or LLM-generated JavaScript in the same page context.
- For a production application, move API calls and sensitive tool execution to a backend service.
- Validate tool inputs and outputs before executing actions.
- Add rate limiting, authentication, logging, and permission controls before deployment.

---

## Acknowledgements

- **AI Pipe** for proxy API workflow support.
- **OpenAI, Anthropic, and Google** for LLM-provider ecosystems.
- **Bootstrap** for UI components and styling.

---

## Future Improvements

- Add conversation persistence with `IndexedDB` or `localStorage`.
- Support streaming token-by-token model responses.
- Add retrieval-augmented generation (RAG) for uploaded documents.
- Add structured tool-call validation.
- Add tool-call tracing and evaluation.
- Move API-key handling and sensitive tools to a secure backend.
- Add rate limiting and authentication for deployment.
