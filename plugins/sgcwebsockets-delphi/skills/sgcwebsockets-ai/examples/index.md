# Examples Catalog

Every shipped sgcWebSockets demo, grouped by category. Each entry lists the components it uses (linked to their API page) and the demo `dir` (under `delphi\Demos`).

Total demos: 8

## AI

### OpenAI RealTime API

Live audio transcription using the OpenAI RealTime WebSocket API with microphone input and streaming results

Components: TsgcWSAPI_OpenAI, TsgcWebSocketClient, [TsgcAudioRecorderWave](../reference/api/TsgcAudioRecorderWave.md)

Demo: `15.AI/01.QuickStart/06.RealTime`

### AI ChatBot

Voice-driven AI chatbot using OpenAI speech-to-text and text-to-speech with multi-language support

Components: [TsgcAIOpenAIChatBot](../reference/api/TsgcAIOpenAIChatBot.md)

Demo: `15.AI/02.Applications/01.ChatBot`

### AI Translator

Real-time voice translation using OpenAI Whisper transcription with optional text-to-speech output

Components: [TsgcAIOpenAITranslator](../reference/api/TsgcAIOpenAITranslator.md)

Demo: `15.AI/02.Applications/02.Translator`

### Questions & Answers

Retrieval-Augmented Generation (RAG) using OpenAI embeddings with file-based or Pinecone vector databases

Components: [TsgcAIOpenAIChatBot](../reference/api/TsgcAIOpenAIChatBot.md), [TsgcAIOpenAIEmbeddings](../reference/api/TsgcAIOpenAIEmbeddings.md)

Demo: `15.AI/02.Applications/03.QA`

### Code Converter

AI-powered source code translation between Delphi, C++Builder, .NET, and Python using ChatGPT

Components: [TsgcAIOpenAIChatBot](../reference/api/TsgcAIOpenAIChatBot.md)

Demo: `15.AI/02.Applications/04.CodeConverter`

### OpenAI Assistant

Full-featured OpenAI Assistants API client with Code Interpreter, File Search, Function Calling, and Streaming

Components: [TsgcAIOpenAIAssistant](../reference/api/TsgcAIOpenAIAssistant.md)

Demo: `15.AI/02.Applications/05.Assistant`

### MCP Server

Model Context Protocol server exposing Tools, Prompts, and Resources over HTTP/SSE with authentication support

Components: [TsgcWSAPIServer_MCP](../reference/api/TsgcWSAPIServer_MCP.md), TsgcWebSocketHTTPServer

Demo: `15.AI/03.MCP/01.MCP_Server`

### MCP Client

Model Context Protocol client for discovering and invoking Tools, Prompts, and Resources from MCP servers

Components: [TsgcWSAPIClient_MCP](../reference/api/TsgcWSAPIClient_MCP.md)

Demo: `15.AI/03.MCP/02.MCP_Client`

