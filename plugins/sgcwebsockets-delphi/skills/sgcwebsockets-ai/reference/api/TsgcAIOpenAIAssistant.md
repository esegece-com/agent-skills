# TsgcAIOpenAIAssistant

unit: sgcAI
Edition: Enterprise

Add `sgcAI` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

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
function GetAssistant(const aAssistantId: string) : TsgcOpenAIClass_Assistant;
function ListAssistants: TsgcOpenAIClass_Response_List_Assistants;
function CreateThread: TsgcOpenAIClass_Thread;
function GetThread(const aThreadId: string): TsgcOpenAIClass_Thread;
function UploadVectorStoreFile(const aVectorStoreName, aFilename: string): Boolean;
function GetVectorStoreFiles(const aVectorStoreName: string) : TsgcOpenAIClass_Response_List_VectorStoreFiles;
function CreateMessageText(const aThreadId, aText: string; const aRole: string = 'user'): TsgcOpenAIClass_Message;
function GetMessages(const aThreadId: string; aRunId: string; const aLimit: Integer = 20; aOrder: string = 'desc'; aAfter: string = ''; aBefore: string = ''): TsgcOpenAIClass_Response_List_Messages;
function CreateRun(const aThreadId: string; aStream: Boolean = False) : TsgcOpenAIClass_Run;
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

