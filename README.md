# Smart Model Router Gateway

A simple HTTP gateway in Node.js + TypeScript to route prompts to LLM models via OpenRouter.

## Overview

This project starts a Fastify server with a `POST /chat` endpoint.
When it receives a question, it calls the OpenRouter API using a configured model list and returns the generated response.

## Stack

- Node.js
- TypeScript (run with `tsx`)
- Fastify
- OpenRouter SDK
- dotenv

## Prerequisites

- Node.js 20+
- OpenRouter API key

## Setup

1. Install dependencies:

```bash
npm install
```

2. Create a `.env` file in the project root with:

```env
OPENROUTER_API_KEY=your_key_here
```

## Running in development

```bash
npm run dev
```

The application starts at `http://0.0.0.0:3000`.

## Endpoint

### `POST /chat`

Sends a prompt to the models configured in OpenRouter.

Request body:

```json
{
  "question": "What is rate limiting?"
}
```

Validation rules:

- `question` is required
- `question` must have at least 5 characters

`curl` example:

```bash
curl -X POST http://localhost:3000/chat \
  -H "Content-Type: application/json" \
  -d '{"question":"What is rate limiting?"}'
```

## Model configuration

The main configuration is in `src/config.ts`, including:

- `models`
- `temperature`
- `maxTokens`
- `systemPrompt`
- `provider.sort` strategy (e.g., `price`, `throughput`, `latency`)
