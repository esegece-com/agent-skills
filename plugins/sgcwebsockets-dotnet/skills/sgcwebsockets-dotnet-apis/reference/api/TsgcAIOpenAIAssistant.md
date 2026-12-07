# TsgcAIOpenAIAssistant

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcAI

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `TsgcAI_OpenAI_Assistant_Options AssistantOptions { get; set; }` | [TsgcAI_OpenAI_Assistant_Options](../types/TsgcAI_OpenAI_Assistant_Options.md) |
| `TsgcAudioRecorder AudioRecorder { get; set; }` | [TsgcAudioRecorder](../types/TsgcAudioRecorder.md) |
| `TsgcHTTPOpenAI_Options OpenAIOptions { get; set; }` | [TsgcHTTPOpenAI_Options](../types/TsgcHTTPOpenAI_Options.md) |
| `TsgcSpeechToText SpeechToText { get; set; }` | [TsgcSpeechToText](../types/TsgcSpeechToText.md) |
| `TsgcTextToSpeech TextToSpeech { get; set; }` | [TsgcTextToSpeech](../types/TsgcTextToSpeech.md) |

## Events

| Event | Handler |
| --- | --- |
| `OnAudioStart` | [TsgcOpenAIAudioStart](../types/TsgcOpenAIAudioStart.md) |
| `OnAudioStop` | [TsgcOpenAIAudioStop](../types/TsgcOpenAIAudioStop.md) |
| `OnFunctionCall` | [TsgcOpenAIFunctionCall](../types/TsgcOpenAIFunctionCall.md) |
| `OnStreamDone` | [TsgcOpenAIStreamDone](../types/TsgcOpenAIStreamDone.md) |
| `OnStreamError` | [TsgcOpenAIStreamError](../types/TsgcOpenAIStreamError.md) |
| `OnStreamMessage` | [TsgcOpenAIStreamMessage](../types/TsgcOpenAIStreamMessage.md) |
| `OnStreamMessageDelta` | [TsgcOpenAIStreamMessageDelta](../types/TsgcOpenAIStreamMessageDelta.md) |
| `OnStreamRun` | [TsgcOpenAIStreamRun](../types/TsgcOpenAIStreamRun.md) |

## Methods

| Method | Returns |
| --- | --- |
| `TsgcOpenAIClass_Assistant CreateAssistant()` | [TsgcOpenAIClass_Assistant](../types/TsgcOpenAIClass_Assistant.md) |
| `TsgcOpenAIClass_Message CreateMessageText(string aThreadId, string aText, string aRole)` | [TsgcOpenAIClass_Message](../types/TsgcOpenAIClass_Message.md) |
| `TsgcOpenAIClass_Run CreateRun(string aThreadId, bool aStream)` | [TsgcOpenAIClass_Run](../types/TsgcOpenAIClass_Run.md) |
| `TsgcOpenAIClass_Run CreateRunAndWait(string aThreadId, int aTimeout, bool aStream)` | [TsgcOpenAIClass_Run](../types/TsgcOpenAIClass_Run.md) |
| `TsgcOpenAIClass_Thread CreateThread()` | [TsgcOpenAIClass_Thread](../types/TsgcOpenAIClass_Thread.md) |
| `void Dispose()` | `void` |
| `TsgcOpenAIClass_Assistant GetAssistant(string aAssistantId)` | [TsgcOpenAIClass_Assistant](../types/TsgcOpenAIClass_Assistant.md) |
| `TsgcOpenAIClass_Response_List_Messages GetMessages(string aThreadId, string aRunId, int aLimit, string aOrder, string aAfter, string aBefore)` | [TsgcOpenAIClass_Response_List_Messages](../types/TsgcOpenAIClass_Response_List_Messages.md) |
| `TsgcOpenAIClass_Run GetRun(string aThreadId, string aRunId)` | [TsgcOpenAIClass_Run](../types/TsgcOpenAIClass_Run.md) |
| `TsgcOpenAIClass_Thread GetThread(string aThreadId)` | [TsgcOpenAIClass_Thread](../types/TsgcOpenAIClass_Thread.md) |
| `TsgcOpenAIClass_Response_List_VectorStoreFiles GetVectorStoreFiles(string aVectorStoreName)` | [TsgcOpenAIClass_Response_List_VectorStoreFiles](../types/TsgcOpenAIClass_Response_List_VectorStoreFiles.md) |
| `TsgcOpenAIClass_Response_List_Assistants ListAssistants()` | [TsgcOpenAIClass_Response_List_Assistants](../types/TsgcOpenAIClass_Response_List_Assistants.md) |
| `void Start()` | `void` |
| `void Stop()` | `void` |
| `bool UploadVectorStoreFile(string aVectorStoreName, string aFilename)` | `bool` |

