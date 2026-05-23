# AI Debugger Assistant

AI Debugger Assistant is an autonomous code debugging tool built with the MERN stack, Groq AI, and the Model Context Protocol (MCP). Users upload their project as a ZIP file along with a prompt describing the bug. The AI agent then inspects the codebase, runs commands, analyzes logs, and applies fixes on its own.

## Pages

- [[Getting Started](https://claude.ai/chat/Getting-Started)](Getting-Started)
- [[Architecture](https://claude.ai/chat/Architecture)](Architecture)
- [[MCP Server](https://claude.ai/chat/MCP-Server)](MCP-Server)
- [[Authentication](https://claude.ai/chat/Authentication)](Authentication)
- [[API Reference](https://claude.ai/chat/API-Reference)](API-Reference)
- [[Deployment](https://claude.ai/chat/Deployment)](Deployment)

## How it works

The user uploads a ZIP file and a debug prompt. The backend extracts the project and starts an AI agent loop powered by Groq AI. The agent calls MCP tools to inspect the project step by step — listing files, reading code, running commands, and writing fixes. Once the agent has enough information, it returns a final debug report to the user.

## Links

- Live: https://ai-debugger-assistant-geyf.vercel.app
- Repository: https://github.com/Manvendra-2006/AI-Debugger-Assistant