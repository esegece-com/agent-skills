# TsgcWhatsApp_Client

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcLibs

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `TsgcWSCircuitBreaker CircuitBreaker { get; set; }` | [TsgcWSCircuitBreaker](../types/TsgcWSCircuitBreaker.md) |
| `bool Log { get; set; }` | `bool` |
| `TsgcWhatsAppLogFile LogOptions { get; set; }` | [TsgcWhatsAppLogFile](../types/TsgcWhatsAppLogFile.md) |
| `int MaxChunkSize { get; set; }` | `int` |
| `long MaxResponseSize { get; set; }` | `long` |
| `bool NoInsecureRedirect { get; set; }` | `bool` |
| `TwsNotifyEvent NotifyEvents { get; set; }` | [TwsNotifyEvent](../types/TwsNotifyEvent.md) |
| `TsgcHTTPRateLimit_Options RateLimit { get; set; }` | [TsgcHTTPRateLimit_Options](../types/TsgcHTTPRateLimit_Options.md) |
| `int ReadTimeout { get; set; }` | `int` |
| `bool RejectPublicSuffixCookies { get; set; }` | `bool` |
| `TsgcIdHTTPRetry_Options RetryOptions { get; set; }` | [TsgcIdHTTPRetry_Options](../types/TsgcIdHTTPRetry_Options.md) |
| `TsgcWhatsApp_Server_Options ServerOptions { get; }` | [TsgcWhatsApp_Server_Options](../types/TsgcWhatsApp_Server_Options.md) |
| `bool StripAuthOnCrossHostRedirect { get; set; }` | `bool` |
| `TsgcWhatsAppTLS_Options TLSOptions { get; set; }` | [TsgcWhatsAppTLS_Options](../types/TsgcWhatsAppTLS_Options.md) |
| `bool UseChunkedTransferEncoding { get; set; }` | `bool` |
| `bool UseExpect100Continue { get; set; }` | `bool` |
| `TsgcWhatsApp_Client_Options WhatsAppOptions { get; set; }` | [TsgcWhatsApp_Client_Options](../types/TsgcWhatsApp_Client_Options.md) |

## Events

| Event | Handler |
| --- | --- |
| `OnBeforeSendMessage` | [TsgcOnWhatsAppClientBeforeSendMessage](../types/TsgcOnWhatsAppClientBeforeSendMessage.md) |
| `OnBeforeSubscribe` | [TsgcOnWhatsAppServerBeforeSubscribe](../types/TsgcOnWhatsAppServerBeforeSubscribe.md) |
| `OnHTTPAPIException` | [TsgcHTTPAPIExceptionEvent](../types/TsgcHTTPAPIExceptionEvent.md) |
| `OnHTTPAPISSE` | [TsgcHTTPAPISSEEvent](../types/TsgcHTTPAPISSEEvent.md) |
| `OnMessageReceived` | [TsgcOnWhatsAppClientMessageReceived](../types/TsgcOnWhatsAppClientMessageReceived.md) |
| `OnMessageSent` | [TsgcOnWhatsAppClientMessageSent](../types/TsgcOnWhatsAppClientMessageSent.md) |
| `OnRawMessage` | [TsgcOnWhatsAppServerMessage](../types/TsgcOnWhatsAppServerMessage.md) |

## Methods

| Method | Returns |
| --- | --- |
| `void Abort()` | `void` |
| `string Delete(string aURL, List<string> aHeader, string aBody)` | `string` |
| `string DeleteMedia(string aObjectId)` | `string` |
| `void Dispose()` | `void` |
| `bool DownloadMedia(string aObjectId, Stream aStream)` | `bool` |
| `bool DownloadMedia(string aObjectId, string aFileName)` | `bool` |
| `string Get(string aURL, List<string> aHeaders, bool aSSE)` | `string` |
| `bool MarkMessageRead(string aMessageId, string aPhoneNumberId)` | `bool` |
| `string Patch(string aURL, string aBody, List<string> aHeaders)` | `string` |
| `string Post(string aURL, string aBody, List<string> aHeaders, TsgcMultipartFormData aMultipartFormData, bool aForceHTTP1, bool aSSE, List<string> aResponseHeaders)` | `string` |
| `void Post(string aURL, string aBody, Stream aResponseStream, List<string> aHeaders)` | `void` |
| `string Put(string aURL, string aBody, List<string> aHeaders)` | `string` |
| `string Query(string aURL, string aBody, List<string> aHeaders, TsgcMultipartFormData aMultipartFormData, bool aForceHTTP1, bool aSSE, List<string> aResponseHeaders)` | `string` |
| `void Query(string aURL, string aBody, Stream aResponseStream, List<string> aHeaders)` | `void` |
| `string SendFileAudio(string aTo, string aFileName, string aFileType, string aPhoneNumberId)` | `string` |
| `string SendFileDocument(string aTo, string aFileName, string aFileType, string aCaption, string aPhoneNumberId)` | `string` |
| `string SendFileImage(string aTo, string aFileName, string aFileType, string aCaption, string aPhoneNumberId)` | `string` |
| `string SendFileSticker(string aTo, string aFileName, string aFileType, string aPhoneNumberId)` | `string` |
| `string SendFileVideo(string aTo, string aFileName, string aFileType, string aPhoneNumberId)` | `string` |
| `string SendMessage(string aTo, TsgcWhatsApp_Send_Message aMessage, string aPhoneNumberId)` | `string` |
| `string SendMessageAudio(string aTo, string aLink, string aPhoneNumberId, TsgcWhatsApp_Message_Options aOptions)` | `string` |
| `string SendMessageContact(string aTo, string aName, string aPhone, string aEmail, string aPhoneNumberId, TsgcWhatsApp_Message_Options aOptions)` | `string` |
| `string SendMessageDocument(string aTo, string aLink, string aCaption, string aFileName, string aPhoneNumberId, TsgcWhatsApp_Message_Options aOptions)` | `string` |
| `string SendMessageImage(string aTo, string aLink, string aCaption, string aPhoneNumberId, TsgcWhatsApp_Message_Options aOptions)` | `string` |
| `string SendMessageInteractiveButtons(string aTo, string aHeader, string aBody, string aFooter, string aButtonText, string[] aButtons, string aPhoneNumberId, TsgcWhatsApp_Message_Options aOptions)` | `string` |
| `string SendMessageInteractiveList(string aTo, string aHeader, string aBody, string aFooter, string aButtonText, string[] aRows, string aPhoneNumberId, TsgcWhatsApp_Message_Options aOptions)` | `string` |
| `string SendMessageLocation(string aTo, string aLongitude, string aLatitude, string aName, string aAddress, string aPhoneNumberId, TsgcWhatsApp_Message_Options aOptions)` | `string` |
| `string SendMessageReaction(string aTo, string aMessageId, string aEmoji, string aPhoneNumberId)` | `string` |
| `string SendMessageSticker(string aTo, string aLink, string aPhoneNumberId, TsgcWhatsApp_Message_Options aOptions)` | `string` |
| `string SendMessageTemplate(string aTo, string aTemplate, string aLanguageCode, string aPhoneNumberId, TsgcWhatsApp_Message_Options aOptions)` | `string` |
| `string SendMessageTemplate(string aTo, TsgcWhatsApp_Send_Message_Template aTemplate, string aPhoneNumberId)` | `string` |
| `string SendMessageText(string aTo, string aMessage, string aPhoneNumberId, TsgcWhatsApp_Message_Options aOptions)` | `string` |
| `string SendMessageVideo(string aTo, string aLink, string aPhoneNumberId, TsgcWhatsApp_Message_Options aOptions)` | `string` |
| `string SendTest(string aTo, string aPhoneNumberId)` | `string` |
| `void StartServer()` | `void` |
| `void StopServer()` | `void` |
| `string UploadMedia(string aFileName, string aFileType, string aPhoneNumberId)` | `string` |

