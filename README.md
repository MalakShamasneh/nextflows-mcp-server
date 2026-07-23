# NextFlows MCP Server

This repository contains my work, assignments, and project progress for the **NextFlows Academy – Building an MCP for an AI Engine** program.

Throughout this academy, I am learning the **Model Context Protocol (MCP)** by building a complete MCP server from scratch while documenting my learning journey, implementation decisions, and hands-on exercises.

---

## About the Project

The goal of this project is to explore how AI models can securely communicate with external tools and services using the **Model Context Protocol (MCP)**.

The project currently includes a **TypeScript-based MCP server** with an initial `greet` tool, successfully tested using the **MCP Inspector**.

Throughout the academy, I will:

- Learn the fundamentals of the Model Context Protocol (MCP)
- Build a complete MCP server from scratch
- Implement custom MCP tools, resources, and prompts
- Design and validate JSON Schemas using Zod
- Connect the MCP server to an AI engine
- Complete weekly assignments and hands-on exercises
- Document my learning journey and project progress

---

## Technologies

- Node.js
- TypeScript
- Model Context Protocol (MCP)
- MCP TypeScript SDK
- Zod
- JSON Schema
- Git & GitHub
- Visual Studio Code

---

## Current Project Structure

```text
nextflows-mcp-server/
├── README.md
├── package.json
├── package-lock.json
├── tsconfig.json
├── .gitignore
└── src/
    └── index.ts
```

> The project structure will continue to evolve as additional tools, resources, prompts, and documentation are implemented throughout the academy.

---

## Prerequisites

Before running this project, make sure you have:

- Node.js (v20 or later)
- npm
- Git
- Visual Studio Code (recommended)

---

## Installation

Clone the repository:

```bash
git clone https://github.com/MalakShamasneh/nextflows-mcp-server.git
```

Navigate to the project directory:

```bash
cd nextflows-mcp-server
```

Install the dependencies:

```bash
npm install
```

---

## Running the Project

Start the MCP server in development mode:

```bash
npm run dev
```

The server communicates using the **STDIO transport** and can be tested using the **MCP Inspector**.

Launch the Inspector:

```bash
npx @modelcontextprotocol/inspector
```

On Windows, configure it with:

```text
Command:
npx.cmd

Arguments:
tsx src/index.ts
```

The current implementation provides a simple **`greet`** tool for testing and learning purposes.

---

## Learning Progress

- [x] Git & GitHub Setup
- [x] MCP Fundamentals
- [x] Development Environment Setup
- [x] Build the First MCP Server
- [x] Implement the First MCP Tool (`greet`)
- [x] Test the Server using MCP Inspector
- [ ] Build MCP Resources
- [ ] Build Prompt Templates
- [ ] Connect the Server to an AI Engine
- [ ] Build a Complete MCP Server

---

## Program

**NextFlows Academy – Building an MCP for an AI Engine**

https://nextflows.ai/academy/apply?cohort=1&program=building-mcp-ai-engines

---

## Author

**Malak Shamasneh**

Computer Engineering Student  
Birzeit University