# TsgcAIOpenAIAssistant

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcAI

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Overview

The Assistants API allows you to build AI assistants within your own applications.

The Assistants API allows you to build AI assistants within your own applications. An Assistant has instructions and can leverage models, tools, and files to respond to user queries. The Assistants API currently supports three types of tools: Code Interpreter, File Search, and Function calling.

### Overview

A typical integration of the Assistants API has the following flow:

- Create an Assistant by defining its custom instructions and picking a model. If helpful, add files and enable tools like Code Interpreter, File Search, and Function calling.
- Create a Thread when a user starts a conversation.
- Add Messages to the Thread as the user asks questions.
- Run the Assistant on the Thread to generate a response by calling the model and the tools.

#### Step 1: Create an Assistant

An Assistant represents an entity that can be configured to respond to a user's messages using several parameters like model, instructions, and tools.

```csharp
    // Create a new assistant
    var oAssistant = new TsgcAIOpenAIAssistant(null);
    // Set your API key
    oAssistant.OpenAIOptions.ApiKey = txtAPIKey.Text;
    // Assistant options
    oAssistant.AssistantOptions.Name = "Math Tutor";
    oAssistant.AssistantOptions.Instructions.Text = "You are a personal math tutor. Write and run code to answer math questions.";
    oAssistant.AssistantOptions.Model = "gpt-6-astra";
    // Create the assistant
    oAssistant.CreateAssistant();
```

#### Step 2: Create a Thread

A Thread represents a conversation between a user and one or many Assistants. You can create a Thread when a user (or your AI application) starts a conversation with your Assistant.

```csharp
    oThread = oAssistant.CreateThread();
```

#### Step 3: Add a Message to the Thread and Run

The contents of the messages your users or applications create are added as Message objects to the Thread. Messages can contain both text and files. There is no limit to the number of Messages you can add to Threads — we smartly truncate any context that does not fit into the model's context window.

Once all the user Messages have been added to the Thread, you can Run the Thread with any Assistant. Creating a Run uses the model and tools associated with the Assistant to generate a response. These responses are added to the Thread as assistant Messages.

```csharp
    void SendMessage(TsgcAIOpenAIAssistant oAssistant, TsgcAIClass_Thread oThread, string aMessage)
    {
        DoLog("[user]: " + aMessage);
        var oMessage = oAssistant.CreateMessageText(oThread.Id, aMessage);
        if (oMessage != null)
        {
            var oRun = oAssistant.CreateRunAndWait(oThread.Id);
            if (oRun != null)
            {
                var oMessages = oAssistant.GetMessages(oThread.Id, oRun.Id);
                if (oMessages != null && oMessages.Messages.Length > 0)
                {
                    for (int i = 0; i < oMessages.Messages.Length; i++)
                    {
                        DoLog("[assistant]: " + DoFormatResponse(oMessages.Messages[i].ContentText + "\r\n"));
                    }
                }
            }
        }
    }
```

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `TsgcAI_OpenAI_Assistant_Options AssistantOptions { get; set; }` | [TsgcAI_OpenAI_Assistant_Options](../types/TsgcAI_OpenAI_Assistant_Options.md) | Assistant definition used by CreateAssistant: Name, Instructions, Model, Temperature, TopP and the Tools block (FileSearch, CodeInterpreter, Functions). |
| `TsgcAudioRecorder AudioRecorder { get; set; }` | [TsgcAudioRecorder](../types/TsgcAudioRecorder.md) | Optional TsgcAudioRecorder component that captures microphone input so Start / Stop can feed voice prompts into the assistant. |
| `TsgcHTTPOpenAI_Options OpenAIOptions { get; set; }` | [TsgcHTTPOpenAI_Options](../types/TsgcHTTPOpenAI_Options.md) | OpenAI transport settings, including ApiKey, Organization, Project and HTTP options used for every Assistants API v2 request. |
| `TsgcSpeechToText SpeechToText { get; set; }` | [TsgcSpeechToText](../types/TsgcSpeechToText.md) | |
| `TsgcTextToSpeech TextToSpeech { get; set; }` | [TsgcTextToSpeech](../types/TsgcTextToSpeech.md) | Optional TsgcTextToSpeech component used to play assistant replies back to the user as spoken audio. |

## Events

| Event | Handler | Description |
| --- | --- | --- |
| `OnAudioStart` | [TsgcOpenAIAudioStart](../types/TsgcOpenAIAudioStart.md) | Fires when voice capture starts after a call to Start, typically used to update the UI to indicate that the microphone is live. |
| `OnAudioStop` | [TsgcOpenAIAudioStop](../types/TsgcOpenAIAudioStop.md) | Fires when voice capture stops after a call to Stop, once the recorded audio is ready for transcription. |
| `OnFunctionCall` | [TsgcOpenAIFunctionCall](../types/TsgcOpenAIFunctionCall.md) | Fires when a Run requires a tool output; read the requested function Name and Arguments from aRequest and return the result in aResponse.Output. |
| `OnStreamDone` | [TsgcOpenAIStreamDone](../types/TsgcOpenAIStreamDone.md) | Fires once when the Server-Sent Event stream ends cleanly, signalling that no more deltas will arrive for the current Run. |
| `OnStreamError` | [TsgcOpenAIStreamError](../types/TsgcOpenAIStreamError.md) | Fires when the stream reports an error (server error, timeout, cancelled Run) so the caller can log or retry. |
| `OnStreamMessage` | [TsgcOpenAIStreamMessage](../types/TsgcOpenAIStreamMessage.md) | Fires on thread.message stream events (created, in_progress, completed) and exposes the full TsgcOpenAIClass_Message plus the raw JSON. |
| `OnStreamMessageDelta` | [TsgcOpenAIStreamMessageDelta](../types/TsgcOpenAIStreamMessageDelta.md) | Fires for every thread.message.delta chunk, delivering the incremental text or tool-call fragment produced by the Assistant. |
| `OnStreamRun` | [TsgcOpenAIStreamRun](../types/TsgcOpenAIStreamRun.md) | Fires on every thread.run stream event (queued, in_progress, requires_action, completed...) so the application can react to Run lifecycle changes. |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `TsgcOpenAIClass_Assistant CreateAssistant()` | [TsgcOpenAIClass_Assistant](../types/TsgcOpenAIClass_Assistant.md) | Creates a new Assistant on the OpenAI service using the current AssistantOptions (Name, Instructions, Model, Tools). |
| `TsgcOpenAIClass_Message CreateMessageText(string aThreadId, string aText, string aRole)` | [TsgcOpenAIClass_Message](../types/TsgcOpenAIClass_Message.md) | Appends a text message to an existing Thread, typically with role 'user', before starting a Run. |
| `TsgcOpenAIClass_Run CreateRun(string aThreadId, bool aStream)` | [TsgcOpenAIClass_Run](../types/TsgcOpenAIClass_Run.md) | Starts a Run on the given Thread using the current Assistant; pass aStream = True to receive the response via Server-Sent Events. |
| `TsgcOpenAIClass_Run CreateRunAndWait(string aThreadId, int aTimeout, bool aStream)` | [TsgcOpenAIClass_Run](../types/TsgcOpenAIClass_Run.md) | Starts a Run and blocks until it completes, fails or times out, polling the Run status and dispatching OnFunctionCall when tool outputs are required. |
| `TsgcOpenAIClass_Thread CreateThread()` | [TsgcOpenAIClass_Thread](../types/TsgcOpenAIClass_Thread.md) | Creates a new conversation Thread that will hold the messages exchanged with the Assistant. |
| `void Dispose()` | `void` | |
| `TsgcOpenAIClass_Assistant GetAssistant(string aAssistantId)` | [TsgcOpenAIClass_Assistant](../types/TsgcOpenAIClass_Assistant.md) | |
| `TsgcOpenAIClass_Response_List_Messages GetMessages(string aThreadId, string aRunId, int aLimit, string aOrder, string aAfter, string aBefore)` | [TsgcOpenAIClass_Response_List_Messages](../types/TsgcOpenAIClass_Response_List_Messages.md) | |
| `TsgcOpenAIClass_Run GetRun(string aThreadId, string aRunId)` | [TsgcOpenAIClass_Run](../types/TsgcOpenAIClass_Run.md) | |
| `TsgcOpenAIClass_Thread GetThread(string aThreadId)` | [TsgcOpenAIClass_Thread](../types/TsgcOpenAIClass_Thread.md) | |
| `TsgcOpenAIClass_Response_List_VectorStoreFiles GetVectorStoreFiles(string aVectorStoreName)` | [TsgcOpenAIClass_Response_List_VectorStoreFiles](../types/TsgcOpenAIClass_Response_List_VectorStoreFiles.md) | |
| `TsgcOpenAIClass_Response_List_Assistants ListAssistants()` | [TsgcOpenAIClass_Response_List_Assistants](../types/TsgcOpenAIClass_Response_List_Assistants.md) | Returns the list of Assistants registered under the OpenAI account identified by OpenAIOptions.ApiKey. |
| `void Start()` | `void` | Starts the AudioRecorder so the user can dictate a voice prompt that will be transcribed and sent to the Assistant. |
| `void Stop()` | `void` | Stops the AudioRecorder, ending voice capture and triggering transcription of the recorded audio. |
| `bool UploadVectorStoreFile(string aVectorStoreName, string aFilename)` | `bool` | Uploads a local file to OpenAI, attaches it to a named Vector Store and binds that store to the Assistant for File Search. |

## Method details

### CreateAssistant

Creates a new Assistant on the OpenAI service using the current AssistantOptions (Name, Instructions, Model, Tools).

```csharp
TsgcOpenAIClass_Assistant CreateAssistant();
```

**Returns:** The newly created Assistant with its server-assigned Id, or nil on failure. The instance is cached internally and reused by CreateRun and UploadVectorStoreFile. (`TsgcOpenAIClass_Assistant`)

**Remarks**

CreateAssistant posts to /v1/assistants using the values currently set in AssistantOptions. Configure Name, Instructions, Model, Temperature, TopP and the Tools block (FileSearch, CodeInterpreter, Functions) before calling it. When AssistantOptions.Tools.Functions.Enabled is true, the Functions.Functions string list must contain a JSON array in the OpenAI tools schema; each function entry is parsed and registered as a Tool. The returned Assistant is also stored in an internal field so subsequent Run and VectorStore operations can reference it without repeating the Id. Call ListAssistants or GetAssistant to reuse an Assistant that was created in a previous session.

### CreateMessageText

Appends a text message to an existing Thread, typically with role 'user', before starting a Run.

```csharp
TsgcOpenAIClass_Message CreateMessageText(string aThreadId, string aText, string aRole);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aThreadId` | `string` | Identifier of the Thread that will receive the message, as returned by CreateThread. |
| `aText` | `string` | Plain text content of the message. The method JSON-escapes the value automatically, so pass the raw string. |
| `aRole` | `string` | Role of the author; defaults to 'user'. Use 'assistant' only when replaying a prior conversation. |

**Returns:** The created Message with its server-assigned Id and metadata, or nil on failure. (`TsgcOpenAIClass_Message`)

**Remarks**

CreateMessageText is the standard way to push a user prompt into a Thread. It posts to /v1/threads/{thread_id}/messages with a single text content block. Call it once per user turn, then invoke CreateRun or CreateRunAndWait to generate the Assistant reply. For multimodal input (images, files) build a TsgcOpenAIClass_Request_Message directly and call OpenAI.CreateMessage. Do not pre-escape aText: the component handles JSON encoding internally.

### CreateRun

Starts a Run on the given Thread using the current Assistant; pass aStream = True to receive the response via Server-Sent Events.

```csharp
TsgcOpenAIClass_Run CreateRun(string aThreadId, bool aStream);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aThreadId` | `string` | Identifier of the Thread on which the Run must execute, as returned by CreateThread. |
| `aStream` | `bool` | When True, the Run is requested with stream = true and results arrive through the OnStream* events via Server-Sent Events. Default is False. |

**Returns:** The Run object representing the newly started execution. When aStream is True the Run is delivered incrementally through OnStreamRun. (`TsgcOpenAIClass_Run`)

**Remarks**

CreateRun wraps POST /v1/threads/{thread_id}/runs using the Assistant created or loaded earlier. In non-streaming mode the caller must poll GetRun (or use CreateRunAndWait) until Run.Status becomes 'completed'. In streaming mode the component opens an SSE channel and forwards chunks to OnStreamMessage, OnStreamMessageDelta, OnStreamRun, OnStreamDone and OnStreamError. If a function tool is required, OnFunctionCall fires with status 'requires_action'; return the tool output through aResponse.Output and the Run resumes automatically.

### CreateRunAndWait

Starts a Run and blocks until it completes, fails or times out, polling the Run status and dispatching OnFunctionCall when tool outputs are required.

```csharp
TsgcOpenAIClass_Run CreateRunAndWait(string aThreadId, int aTimeout, bool aStream);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aThreadId` | `string` | Identifier of the Thread on which the Run must execute. |
| `aTimeout` | `int` | Maximum time in milliseconds to wait for the Run to leave the queued / in_progress / requires_action states. Default is 30000 (30 s). |
| `aStream` | `bool` | When True, the Run is started with streaming enabled and OnStream* events fire while the method still waits for completion. Default is False. |

**Returns:** The final Run object when its Status has reached a terminal value (completed, failed, cancelled, expired), or the last observed Run when aTimeout elapses first. (`TsgcOpenAIClass_Run`)

**Remarks**

CreateRunAndWait is a synchronous helper built on top of CreateRun. It polls Run.Status every iteration while it is queued, in_progress or requires_action. When the Assistant needs a tool output (requires_action), it calls OnFunctionCall and submits the caller-supplied result back to the API so the Run can continue. When Run.Status becomes terminal, or aTimeout elapses, the method returns. Use this method for blocking, request/response style code; for interactive UIs prefer CreateRun with aStream = True to receive incremental deltas through OnStreamMessageDelta.

### CreateThread

Creates a new conversation Thread that will hold the messages exchanged with the Assistant.

```csharp
TsgcOpenAIClass_Thread CreateThread();
```

**Returns:** The newly created Thread with its server-assigned Id. The instance is cached internally and reused as the default Thread. (`TsgcOpenAIClass_Thread`)

**Remarks**

CreateThread wraps POST /v1/threads. A Thread represents one conversation and can be reused across multiple Runs with the same Assistant. Typically the application creates one Thread per end-user session and stores the returned Id, then uses CreateMessageText and CreateRun on that Id. Use GetThread(aThreadId) to retrieve a Thread created earlier.

### ListAssistants

Returns the list of Assistants registered under the OpenAI account identified by OpenAIOptions.ApiKey.

```csharp
TsgcOpenAIClass_Response_List_Assistants ListAssistants();
```

**Returns:** A list-response object whose Assistants array contains every Assistant currently visible to the account. (`TsgcOpenAIClass_Response_List_Assistants`)

**Remarks**

ListAssistants wraps GET /v1/assistants and is useful when the application needs to reuse an Assistant created in a previous session or to let the user choose one from a UI list. The call honours the current OpenAIOptions (ApiKey, Organization, Project). Combine it with GetAssistant(aAssistantId) to bind the component to an existing Assistant without recreating it.

### Start

Starts the AudioRecorder so the user can dictate a voice prompt that will be transcribed and sent to the Assistant.

```csharp
void Start();
```

**Remarks**

Start activates the associated AudioRecorder and triggers OnAudioStart. An AudioRecorder must be assigned beforehand, otherwise the call has no effect. The captured audio is held by the recorder until Stop is called, at which point it is transcribed (typically through an attached SpeechToText engine) and turned into a user message for the Assistant. This method is the entry point of the push-to-talk voice flow.

### Stop

Stops the AudioRecorder, ending voice capture and triggering transcription of the recorded audio.

```csharp
void Stop();
```

**Remarks**

Stop finalises the AudioRecorder session started by Start and raises OnAudioStop. Once the recording is closed, the captured buffer is handed over for transcription and the resulting text is added to the Thread as a user message. Call Stop as soon as the user releases the push-to-talk control to minimise latency before the Assistant receives the prompt.

### UploadVectorStoreFile

Uploads a local file to OpenAI, attaches it to a named Vector Store and binds that store to the Assistant for File Search.

```csharp
bool UploadVectorStoreFile(string aVectorStoreName, string aFilename);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aVectorStoreName` | `string` | Friendly name of the Vector Store to reuse or create. If no store with that name exists on the account, a new one is created automatically. |
| `aFilename` | `string` | Absolute path of the local file to upload (PDF, TXT, MD, DOCX and other OpenAI-supported formats). |

**Returns:** True when the file was uploaded, added to the Vector Store and the Assistant was modified successfully; False otherwise. (`bool`)

**Remarks**

UploadVectorStoreFile performs the full File Search workflow in a single call: it uploads the file with purpose 'assistants' (POST /v1/files), creates or reuses the Vector Store identified by aVectorStoreName, attaches the uploaded file to that store, then updates the Assistant so its ToolResources.FileSearch.VectorStoreIds points to it. The Assistant must already have been created (CreateAssistant) and AssistantOptions.Tools.FileSearch.Enabled must be true for the model to use the uploaded documents. Uploads are synchronous and may take several seconds for large files; wrap the call in a cursor change or background thread.

