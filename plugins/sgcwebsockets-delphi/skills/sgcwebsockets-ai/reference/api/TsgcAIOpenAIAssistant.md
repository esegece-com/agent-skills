# TsgcAIOpenAIAssistant

unit: sgcAI
Edition: Enterprise

Add `sgcAI` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

The Assistants API allows you to build AI assistants within your own applications.

The Assistants API allows you to build AI assistants within your own applications. An Assistant has instructions and can leverage models, tools, and files to respond to user queries. The Assistants API currently supports three types of tools: Code Interpreter, File Search, and Function calling.

**Overview**

A typical integration of the Assistants API has the following flow:

- Create an Assistant by defining its custom instructions and picking a model. If helpful, add files and enable tools like Code Interpreter, File Search, and Function calling.
- Create a Thread when a user starts a conversation.
- Add Messages to the Thread as the user asks questions.
- Run the Assistant on the Thread to generate a response by calling the model and the tools.

**Step 1: Create an Assistant**

An Assistant represents an entity that can be configured to respond to a user's messages using several parameters like model, instructions, and tools.

```pascal
    // ... create a new assistant
    oAssistant := TsgcAIOpenAIAssistant.Create(nil);
    // ... set your api key
    oAssistant.OpenAIOptions.ApiKey := txtAPIKey.Text;
    // ... assistant options
    oAssistant.AssistantOptions.Name := 'Math Tutor';
    oAssistant.AssistantOptions.Instructions.Text := 'You are a personal math tutor. Write and run code to answer math questions.';
    oAssistant.AssistantOptions.Model := 'gpt-6-astra';
    // ... create the assistant
    oAssistant.CreateAssistant();
```

```cpp
    // Create a new assistant
    TsgcAIOpenAIAssistant *oAssistant = new TsgcAIOpenAIAssistant(NULL);
    // Set your API key
    oAssistant->OpenAIOptions->ApiKey = txtAPIKey->Text;
    // Assistant options
    oAssistant->AssistantOptions->Name = "Math Tutor";
    oAssistant->AssistantOptions->Instructions->Text = "You are a personal math tutor. Write and run code to answer math questions.";
    oAssistant->AssistantOptions->Model = "gpt-6-astra";
    // Create the assistant
    oAssistant->CreateAssistant();
```

**Step 2: Create a Thread**

A Thread represents a conversation between a user and one or many Assistants. You can create a Thread when a user (or your AI application) starts a conversation with your Assistant.

```pascal
    oThread := oAssistant.CreateThread;
```

```cpp
    oThread = oAssistant->CreateThread();
```

**Step 3: Add a Message to the Thread and Run**

The contents of the messages your users or applications create are added as Message objects to the Thread. Messages can contain both text and files. There is no limit to the number of Messages you can add to Threads — we smartly truncate any context that does not fit into the model's context window.

Once all the user Messages have been added to the Thread, you can Run the Thread with any Assistant. Creating a Run uses the model and tools associated with the Assistant to generate a response. These responses are added to the Thread as assistant Messages.

```pascal
    procedure SendMessage(const oAssistant: TsgcAIOpenAIAssistant; const oThread: TsgcAIClass_Thread; const aMessage: string);
    var
      i: Integer;
      oMessage: TsgcOpenAIClass_Message;
      oMessages: TsgcOpenAIClass_Response_List_Messages;
      oRun: TsgcOpenAIClass_Run;
    begin
      DoLog('[user]: ' + aMessage);
      oMessage := oAssistant.CreateMessageText(oThread.Id, aMessage);
      if Assigned(oMessage) then
      begin
        oRun := oAssistant.CreateRunAndWait(oThread.Id);
        if Assigned(oRun) then
        begin
          oMessages := oAssistant.GetMessages(oThread.Id, oRun.Id);
          if Assigned(oMessages) and (Length(oMessages.Messages) > 0) then
          begin
            for i := 0 to Length(oMessages.Messages) - 1 do
              DoLog('[assistant]: ' + DoFormatResponse(oMessages.Messages[i].ContentText + #13#10));
          end;
        end;
      end;
    end;
```

```cpp
    void SendMessage(TsgcAIOpenAIAssistant *oAssistant, TsgcAIClass_Thread *oThread, const UnicodeString aMessage)
    {
        int i;
        TsgcOpenAIClass_Message *oMessage;
        TsgcOpenAIClass_Response_List_Messages *oMessages;
        TsgcOpenAIClass_Run *oRun;
        DoLog(L"[user]: " + aMessage);
        oMessage = oAssistant->CreateMessageText(oThread->Id, aMessage);
        if (oMessage != NULL)
        {
            oRun = oAssistant->CreateRunAndWait(oThread->Id);
            if (oRun != NULL)
            {
                oMessages = oAssistant->GetMessages(oThread->Id, oRun->Id);
                if (oMessages != NULL && oMessages->Messages.Length > 0)
                {
                    for (i = 0; i < oMessages->Messages.Length; i++)
                    {
                        DoLog(L"[assistant]: " + DoFormatResponse(oMessages->Messages[i]->ContentText + L"\r\n"));
                    }
                }
            }
        }
    }
```

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `TextToSpeech: TsgcTextToSpeech` | [TsgcTextToSpeech](../types/TsgcTextToSpeech.md) | `__property TsgcTextToSpeech * TextToSpeech;` | Optional TsgcTextToSpeech component used to play assistant replies back to the user as spoken audio. |
| `AudioRecorder: TsgcAudioRecorder` | [TsgcAudioRecorder](../types/TsgcAudioRecorder.md) | `__property TsgcAudioRecorder * AudioRecorder;` | Optional TsgcAudioRecorder component that captures microphone input so Start / Stop can feed voice prompts into the assistant. |
| `OpenAIOptions: TsgcHTTPOpenAI_Options` | [TsgcHTTPOpenAI_Options](../types/TsgcHTTPOpenAI_Options.md) | `__property TsgcHTTPOpenAI_Options * OpenAIOptions;` | OpenAI transport settings, including ApiKey, Organization, Project and HTTP options used for every Assistants API v2 request. |
| `AssistantOptions: TsgcAI_OpenAI_Assistant_Options` | [TsgcAI_OpenAI_Assistant_Options](../types/TsgcAI_OpenAI_Assistant_Options.md) | `__property TsgcAI_OpenAI_Assistant_Options * AssistantOptions;` | Assistant definition used by CreateAssistant: Name, Instructions, Model, Temperature, TopP and the Tools block (FileSearch, CodeInterpreter, Functions). |
| `TLSOptions: TsgcHTTPTLS_Options` | [TsgcHTTPTLS_Options](../types/TsgcHTTPTLS_Options.md) | `__property TsgcHTTPTLS_Options * TLSOptions;` |  |
| `Version: String (read-only)` | `String` | `__property UnicodeString Version /* read-only */;` | Read-only sgcWebSockets library version string, useful for diagnostics and bug reports. |
| `SpeechToText: TsgcSpeechToText` | [TsgcSpeechToText](../types/TsgcSpeechToText.md) | `__property TsgcSpeechToText * SpeechToText;` |  |

## Events

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `OnAudioStart: TsgcOpenAIAudioStart` | [TsgcOpenAIAudioStart](../types/TsgcOpenAIAudioStart.md) | `__property TsgcOpenAIAudioStart OnAudioStart;` | Fires when voice capture starts after a call to Start, typically used to update the UI to indicate that the microphone is live. |
| `OnAudioStop: TsgcOpenAIAudioStop` | [TsgcOpenAIAudioStop](../types/TsgcOpenAIAudioStop.md) | `__property TsgcOpenAIAudioStop OnAudioStop;` | Fires when voice capture stops after a call to Stop, once the recorded audio is ready for transcription. |
| `OnStreamMessage: TsgcOpenAIStreamMessage` | [TsgcOpenAIStreamMessage](../types/TsgcOpenAIStreamMessage.md) | `__property TsgcOpenAIStreamMessage OnStreamMessage;` | Fires on thread.message stream events (created, in_progress, completed) and exposes the full TsgcOpenAIClass_Message plus the raw JSON. |
| `OnStreamMessageDelta: TsgcOpenAIStreamMessageDelta` | [TsgcOpenAIStreamMessageDelta](../types/TsgcOpenAIStreamMessageDelta.md) | `__property TsgcOpenAIStreamMessageDelta OnStreamMessageDelta;` | Fires for every thread.message.delta chunk, delivering the incremental text or tool-call fragment produced by the Assistant. |
| `OnStreamRun: TsgcOpenAIStreamRun` | [TsgcOpenAIStreamRun](../types/TsgcOpenAIStreamRun.md) | `__property TsgcOpenAIStreamRun OnStreamRun;` | Fires on every thread.run stream event (queued, in_progress, requires_action, completed...) so the application can react to Run lifecycle changes. |
| `OnStreamError: TsgcOpenAIStreamError` | [TsgcOpenAIStreamError](../types/TsgcOpenAIStreamError.md) | `__property TsgcOpenAIStreamError OnStreamError;` | Fires when the stream reports an error (server error, timeout, cancelled Run) so the caller can log or retry. |
| `OnStreamDone: TsgcOpenAIStreamDone` | [TsgcOpenAIStreamDone](../types/TsgcOpenAIStreamDone.md) | `__property TsgcOpenAIStreamDone OnStreamDone;` | Fires once when the Server-Sent Event stream ends cleanly, signalling that no more deltas will arrive for the current Run. |
| `OnFunctionCall: TsgcOpenAIFunctionCall` | [TsgcOpenAIFunctionCall](../types/TsgcOpenAIFunctionCall.md) | `__property TsgcOpenAIFunctionCall OnFunctionCall;` | Fires when a Run requires a tool output; read the requested function Name and Arguments from aRequest and return the result in aResponse.Output. |

## Methods

Delphi

```pascal
function CreateAssistant: TsgcOpenAIClass_Assistant;
function GetAssistant(const aAssistantId: string): TsgcOpenAIClass_Assistant;
function ListAssistants: TsgcOpenAIClass_Response_List_Assistants;
function CreateThread: TsgcOpenAIClass_Thread;
function GetThread(const aThreadId: string): TsgcOpenAIClass_Thread;
function UploadVectorStoreFile(const aVectorStoreName, aFilename: string): Boolean;
function GetVectorStoreFiles(const aVectorStoreName: string): TsgcOpenAIClass_Response_List_VectorStoreFiles;
function CreateMessageText(const aThreadId, aText: string; const aRole: string = 'user'): TsgcOpenAIClass_Message;
function GetMessages(const aThreadId: string; aRunId: string; const aLimit: Integer = 20; aOrder: string = 'desc'; aAfter: string = ''; aBefore: string = ''): TsgcOpenAIClass_Response_List_Messages;
function CreateRun(const aThreadId: string; aStream: Boolean = False): TsgcOpenAIClass_Run;
function GetRun(const aThreadId, aRunId: string): TsgcOpenAIClass_Run;
function CreateRunAndWait(const aThreadId: string; aTimeout: Integer = 30000; aStream: Boolean = False): TsgcOpenAIClass_Run;
procedure Start;
procedure Stop;
```

C++Builder

```cpp
TsgcOpenAIClass_Assistant * __fastcall CreateAssistant();
TsgcOpenAIClass_Assistant * __fastcall GetAssistant(const UnicodeString aAssistantId);
TsgcOpenAIClass_Response_List_Assistants * __fastcall ListAssistants();
TsgcOpenAIClass_Thread * __fastcall CreateThread();
TsgcOpenAIClass_Thread * __fastcall GetThread(const UnicodeString aThreadId);
bool __fastcall UploadVectorStoreFile(const UnicodeString aVectorStoreName, const UnicodeString aFilename);
TsgcOpenAIClass_Response_List_VectorStoreFiles * __fastcall GetVectorStoreFiles(const UnicodeString aVectorStoreName);
TsgcOpenAIClass_Message * __fastcall CreateMessageText(const UnicodeString aThreadId, const UnicodeString aText, const UnicodeString aRole = 'user');
TsgcOpenAIClass_Response_List_Messages * __fastcall GetMessages(const UnicodeString aThreadId, UnicodeString aRunId, const int aLimit = 20, UnicodeString aOrder = 'desc', UnicodeString aAfter = '', UnicodeString aBefore = '');
TsgcOpenAIClass_Run * __fastcall CreateRun(const UnicodeString aThreadId, bool aStream = False);
TsgcOpenAIClass_Run * __fastcall GetRun(const UnicodeString aThreadId, const UnicodeString aRunId);
TsgcOpenAIClass_Run * __fastcall CreateRunAndWait(const UnicodeString aThreadId, int aTimeout = 30000, bool aStream = False);
void __fastcall Start();
void __fastcall Stop();
```

| Methods | Description |
| --- | --- |
| `CreateAssistant` | Creates a new Assistant on the OpenAI service using the current AssistantOptions (Name, Instructions, Model, Tools). |
| `ListAssistants` | Returns the list of Assistants registered under the OpenAI account identified by OpenAIOptions.ApiKey. |
| `CreateThread` | Creates a new conversation Thread that will hold the messages exchanged with the Assistant. |
| `UploadVectorStoreFile` | Uploads a local file to OpenAI, attaches it to a named Vector Store and binds that store to the Assistant for File Search. |
| `CreateMessageText` | Appends a text message to an existing Thread, typically with role 'user', before starting a Run. |
| `CreateRun` | Starts a Run on the given Thread using the current Assistant; pass aStream = True to receive the response via Server-Sent Events. |
| `CreateRunAndWait` | Starts a Run and blocks until it completes, fails or times out, polling the Run status and dispatching OnFunctionCall when tool outputs are required. |
| `Start` | Starts the AudioRecorder so the user can dictate a voice prompt that will be transcribed and sent to the Assistant. |
| `Stop` | Stops the AudioRecorder, ending voice capture and triggering transcription of the recorded audio. |

## Method details

### CreateAssistant

Creates a new Assistant on the OpenAI service using the current AssistantOptions (Name, Instructions, Model, Tools).

```pascal
function CreateAssistant: TsgcOpenAIClass_Assistant;
```

```cpp
TsgcOpenAIClass_Assistant * __fastcall CreateAssistant();
```

**Returns:** The newly created Assistant with its server-assigned Id, or nil on failure. The instance is cached internally and reused by CreateRun and UploadVectorStoreFile. (`TsgcOpenAIClass_Assistant`)

**Remarks**

CreateAssistant posts to /v1/assistants using the values currently set in AssistantOptions. Configure Name, Instructions, Model, Temperature, TopP and the Tools block (FileSearch, CodeInterpreter, Functions) before calling it. When AssistantOptions.Tools.Functions.Enabled is true, the Functions.Functions string list must contain a JSON array in the OpenAI tools schema; each function entry is parsed and registered as a Tool. The returned Assistant is also stored in an internal field so subsequent Run and VectorStore operations can reference it without repeating the Id. Call ListAssistants or GetAssistant to reuse an Assistant that was created in a previous session.

**Example**

```pascal
Assistant.OpenAIOptions.ApiKey := 'sk-...';
Assistant.AssistantOptions.Name := 'Math Tutor';
Assistant.AssistantOptions.Instructions.Text :=
  'You are a personal math tutor. Write and run code to answer math questions.';
Assistant.AssistantOptions.Model := 'gpt-6-astra';
Assistant.CreateAssistant;
```

### ListAssistants

Returns the list of Assistants registered under the OpenAI account identified by OpenAIOptions.ApiKey.

```pascal
function ListAssistants: TsgcOpenAIClass_Response_List_Assistants;
```

```cpp
TsgcOpenAIClass_Response_List_Assistants * __fastcall ListAssistants();
```

**Returns:** A list-response object whose Assistants array contains every Assistant currently visible to the account. (`TsgcOpenAIClass_Response_List_Assistants`)

**Remarks**

ListAssistants wraps GET /v1/assistants and is useful when the application needs to reuse an Assistant created in a previous session or to let the user choose one from a UI list. The call honours the current OpenAIOptions (ApiKey, Organization, Project). Combine it with GetAssistant(aAssistantId) to bind the component to an existing Assistant without recreating it.

**Example**

```pascal
var
  i: Integer;
  oList: TsgcOpenAIClass_Response_List_Assistants;
begin
  oList := Assistant.ListAssistants;
  for i := Low(oList.Assistants) to High(oList.Assistants) do
    Memo1.Lines.Add(oList.Assistants[i].Id + ' - ' + oList.Assistants[i].Name);
end;
```

### CreateThread

Creates a new conversation Thread that will hold the messages exchanged with the Assistant.

```pascal
function CreateThread: TsgcOpenAIClass_Thread;
```

```cpp
TsgcOpenAIClass_Thread * __fastcall CreateThread();
```

**Returns:** The newly created Thread with its server-assigned Id. The instance is cached internally and reused as the default Thread. (`TsgcOpenAIClass_Thread`)

**Remarks**

CreateThread wraps POST /v1/threads. A Thread represents one conversation and can be reused across multiple Runs with the same Assistant. Typically the application creates one Thread per end-user session and stores the returned Id, then uses CreateMessageText and CreateRun on that Id. Use GetThread(aThreadId) to retrieve a Thread created earlier.

**Example**

```pascal
oThread := Assistant.CreateThread;
// store oThread.Id somewhere so the conversation can be resumed
```

### UploadVectorStoreFile

Uploads a local file to OpenAI, attaches it to a named Vector Store and binds that store to the Assistant for File Search.

```pascal
function UploadVectorStoreFile(const aVectorStoreName, aFilename: string): Boolean;
```

```cpp
bool __fastcall UploadVectorStoreFile(const UnicodeString aVectorStoreName, const UnicodeString aFilename);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aVectorStoreName` | `const string` | Friendly name of the Vector Store to reuse or create. If no store with that name exists on the account, a new one is created automatically. |
| `aFilename` | `const string` | Absolute path of the local file to upload (PDF, TXT, MD, DOCX and other OpenAI-supported formats). |

**Returns:** True when the file was uploaded, added to the Vector Store and the Assistant was modified successfully; False otherwise. (`Boolean`)

**Remarks**

UploadVectorStoreFile performs the full File Search workflow in a single call: it uploads the file with purpose 'assistants' (POST /v1/files), creates or reuses the Vector Store identified by aVectorStoreName, attaches the uploaded file to that store, then updates the Assistant so its ToolResources.FileSearch.VectorStoreIds points to it. The Assistant must already have been created (CreateAssistant) and AssistantOptions.Tools.FileSearch.Enabled must be true for the model to use the uploaded documents. Uploads are synchronous and may take several seconds for large files; wrap the call in a cursor change or background thread.

**Example**

```pascal
if Assistant.UploadVectorStoreFile('sgcVectorStore', 'C:\docs\manual.pdf') then
  ShowMessage('File added to vector store');
```

### CreateMessageText

Appends a text message to an existing Thread, typically with role 'user', before starting a Run.

```pascal
function CreateMessageText(const aThreadId, aText: string; const aRole: string = 'user'): TsgcOpenAIClass_Message;
```

```cpp
TsgcOpenAIClass_Message * __fastcall CreateMessageText(const UnicodeString aThreadId, const UnicodeString aText, const UnicodeString aRole = 'user');
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aThreadId` | `const string` | Identifier of the Thread that will receive the message, as returned by CreateThread. |
| `aText` | `const string` | Plain text content of the message. The method JSON-escapes the value automatically, so pass the raw string. |
| `aRole` | `const string` | Role of the author; defaults to 'user'. Use 'assistant' only when replaying a prior conversation. |

**Returns:** The created Message with its server-assigned Id and metadata, or nil on failure. (`TsgcOpenAIClass_Message`)

**Remarks**

CreateMessageText is the standard way to push a user prompt into a Thread. It posts to /v1/threads/{thread_id}/messages with a single text content block. Call it once per user turn, then invoke CreateRun or CreateRunAndWait to generate the Assistant reply. For multimodal input (images, files) build a TsgcOpenAIClass_Request_Message directly and call OpenAI.CreateMessage. Do not pre-escape aText: the component handles JSON encoding internally.

**Example**

```pascal
oMessage := Assistant.CreateMessageText(oThread.Id,
  'What is the integral of sin(x) from 0 to pi?');
if Assigned(oMessage) then
  Assistant.CreateRunAndWait(oThread.Id);
```

### CreateRun

Starts a Run on the given Thread using the current Assistant; pass aStream = True to receive the response via Server-Sent Events.

```pascal
function CreateRun(const aThreadId: string; aStream: Boolean = False): TsgcOpenAIClass_Run;
```

```cpp
TsgcOpenAIClass_Run * __fastcall CreateRun(const UnicodeString aThreadId, bool aStream = False);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aThreadId` | `const string` | Identifier of the Thread on which the Run must execute, as returned by CreateThread. |
| `aStream` | `Boolean` | When True, the Run is requested with stream = true and results arrive through the OnStream* events via Server-Sent Events. Default is False. |

**Returns:** The Run object representing the newly started execution. When aStream is True the Run is delivered incrementally through OnStreamRun. (`TsgcOpenAIClass_Run`)

**Remarks**

CreateRun wraps POST /v1/threads/{thread_id}/runs using the Assistant created or loaded earlier. In non-streaming mode the caller must poll GetRun (or use CreateRunAndWait) until Run.Status becomes 'completed'. In streaming mode the component opens an SSE channel and forwards chunks to OnStreamMessage, OnStreamMessageDelta, OnStreamRun, OnStreamDone and OnStreamError. If a function tool is required, OnFunctionCall fires with status 'requires_action'; return the tool output through aResponse.Output and the Run resumes automatically.

**Example**

```pascal
// streaming
Assistant.OnStreamMessageDelta := MessageDelta;
Assistant.CreateRun(oThread.Id, True);

// non-streaming (poll-based)
oRun := Assistant.CreateRun(oThread.Id);
```

### CreateRunAndWait

Starts a Run and blocks until it completes, fails or times out, polling the Run status and dispatching OnFunctionCall when tool outputs are required.

```pascal
function CreateRunAndWait(const aThreadId: string; aTimeout: Integer = 30000; aStream: Boolean = False): TsgcOpenAIClass_Run;
```

```cpp
TsgcOpenAIClass_Run * __fastcall CreateRunAndWait(const UnicodeString aThreadId, int aTimeout = 30000, bool aStream = False);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aThreadId` | `const string` | Identifier of the Thread on which the Run must execute. |
| `aTimeout` | `Integer` | Maximum time in milliseconds to wait for the Run to leave the queued / in_progress / requires_action states. Default is 30000 (30 s). |
| `aStream` | `Boolean` | When True, the Run is started with streaming enabled and OnStream* events fire while the method still waits for completion. Default is False. |

**Returns:** The final Run object when its Status has reached a terminal value (completed, failed, cancelled, expired), or the last observed Run when aTimeout elapses first. (`TsgcOpenAIClass_Run`)

**Remarks**

CreateRunAndWait is a synchronous helper built on top of CreateRun. It polls Run.Status every iteration while it is queued, in_progress or requires_action. When the Assistant needs a tool output (requires_action), it calls OnFunctionCall and submits the caller-supplied result back to the API so the Run can continue. When Run.Status becomes terminal, or aTimeout elapses, the method returns. Use this method for blocking, request/response style code; for interactive UIs prefer CreateRun with aStream = True to receive incremental deltas through OnStreamMessageDelta.

**Example**

```pascal
oRun := Assistant.CreateRunAndWait(oThread.Id, 60000);
if Assigned(oRun) and (oRun.Status = 'completed') then
  oMessages := Assistant.GetMessages(oThread.Id, oRun.Id);
```

### Start

Starts the AudioRecorder so the user can dictate a voice prompt that will be transcribed and sent to the Assistant.

```pascal
procedure Start;
```

```cpp
void __fastcall Start();
```

**Remarks**

Start activates the associated AudioRecorder and triggers OnAudioStart. An AudioRecorder must be assigned beforehand, otherwise the call has no effect. The captured audio is held by the recorder until Stop is called, at which point it is transcribed (typically through an attached SpeechToText engine) and turned into a user message for the Assistant. This method is the entry point of the push-to-talk voice flow.

**Example**

```pascal
Assistant.AudioRecorder := sgcAudioRecorderWave1;
Assistant.Start; // start capturing microphone input
```

### Stop

Stops the AudioRecorder, ending voice capture and triggering transcription of the recorded audio.

```pascal
procedure Stop;
```

```cpp
void __fastcall Stop();
```

**Remarks**

Stop finalises the AudioRecorder session started by Start and raises OnAudioStop. Once the recording is closed, the captured buffer is handed over for transcription and the resulting text is added to the Thread as a user message. Call Stop as soon as the user releases the push-to-talk control to minimise latency before the Assistant receives the prompt.

**Example**

```pascal
Assistant.Stop; // ends voice capture; transcription is forwarded to the Assistant
```

