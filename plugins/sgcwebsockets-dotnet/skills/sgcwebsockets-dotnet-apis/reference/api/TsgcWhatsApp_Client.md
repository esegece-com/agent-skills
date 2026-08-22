# TsgcWhatsApp_Client

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcLibs

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `string ID { get; set; }` | `string` |
| `bool Log { get; set; }` | `bool` |
| `TsgcWhatsAppLogFile LogOptions { get; set; }` | [TsgcWhatsAppLogFile](../types/TsgcWhatsAppLogFile.md) |
| `SynchronizationContext MainThreadContext { get; set; }` | `SynchronizationContext` |
| `int MaxChunkSize { get; set; }` | `int` |
| `long MaxResponseSize { get; set; }` | `long` |
| `bool NoInsecureRedirect { get; set; }` | `bool` |
| `TwsNotifyEvent NotifyEvents { get; set; }` | [TwsNotifyEvent](../types/TwsNotifyEvent.md) |
| `bool RejectPublicSuffixCookies { get; set; }` | `bool` |
| `TsgcWhatsApp_Server_Options ServerOptions { get; set; }` | [TsgcWhatsApp_Server_Options](../types/TsgcWhatsApp_Server_Options.md) |
| `bool StripAuthOnCrossHostRedirect { get; set; }` | `bool` |
| `TsgcWhatsAppTLS_Options TLSOptions { get; set; }` | [TsgcWhatsAppTLS_Options](../types/TsgcWhatsAppTLS_Options.md) |
| `bool UseChunkedTransferEncoding { get; set; }` | `bool` |
| `bool UseExpect100Continue { get; set; }` | `bool` |
| `string Version { get; }` | `string` |
| `TsgcWhatsApp_Client_Options WhatsAppOptions { get; set; }` | [TsgcWhatsApp_Client_Options](../types/TsgcWhatsApp_Client_Options.md) |

## Events

| Event | Handler |
| --- | --- |
| `OnWhatsAppBeforeSendMessage` | [TsgcWhatsAppBeforeSendMessageEvent](../types/TsgcWhatsAppBeforeSendMessageEvent.md) |
| `OnWhatsAppBeforeSubscribe` | [TsgcWhatsAppBeforeSubscribeEvent](../types/TsgcWhatsAppBeforeSubscribeEvent.md) |
| `OnWhatsAppException` | [TsgcWhatsAppExceptionEvent](../types/TsgcWhatsAppExceptionEvent.md) |
| `OnWhatsAppMessageReceived` | [TsgcWhatsAppMessageReceivedEvent](../types/TsgcWhatsAppMessageReceivedEvent.md) |
| `OnWhatsAppMessageSent` | [TsgcWhatsAppMessageSentEvent](../types/TsgcWhatsAppMessageSentEvent.md) |
| `OnWhatsAppRawMessage` | [TsgcWhatsAppRawMessageEvent](../types/TsgcWhatsAppRawMessageEvent.md) |

## Methods

| Method | Returns |
| --- | --- |
| `void DeleteMedia(string aObjectId)` | `void` |
| `void DownloadMedia(string aObjectId, string aFileName)` | `void` |
| `bool MarkMessageRead(string aMessageId, string aPhoneNumberId)` | `bool` |
| `string SendFileAudio(string aTo, string aFileName, string aFileType, string aPhoneNumberId)` | `string` |
| `string SendFileDocument(string aTo, string aFileName, string aFileType, string aCaption, string aPhoneNumberId)` | `string` |
| `string SendFileImage(string aTo, string aFileName, string aFileType, string aCaption, string aPhoneNumberId)` | `string` |
| `string SendFileSticker(string aTo, string aFileName, string aFileType, string aPhoneNumberId)` | `string` |
| `string SendFileVideo(string aTo, string aFileName, string aFileType, string aPhoneNumberId)` | `string` |
| `string SendMessageAudio(string aTo, string aLink, string aPhoneNumberId)` | `string` |
| `string SendMessageContact(string aTo, string aName, string aPhone, string aEmail, string aPhoneNumberId)` | `string` |
| `string SendMessageDocument(string aTo, string aLink, string aCaption, string aFileName, string aPhoneNumberId)` | `string` |
| `string SendMessageImage(string aTo, string aLink, string aCaption, string aPhoneNumberId)` | `string` |
| `string SendMessageInteractiveButtons(string aTo, string aHeader, string aBody, string aFooter, string aButtonText, string aButton1, string aButton2, string aButton3, string aPhoneNumberId)` | `string` |
| `string SendMessageInteractiveList(string aTo, string aHeader, string aBody, string aFooter, string aButtonText, string aRow1, string aRow2, string aRow3, string aRow4, string aRow5, string aRow6, string aRow7, string aRow8, string aRow9, string aRow10, string aPhoneNumberId)` | `string` |
| `string SendMessageLocation(string aTo, string aLongitude, string aLatitude, string aName, string aAddress, string aPhoneNumberId)` | `string` |
| `string SendMessageSticker(string aTo, string aLink, string aPhoneNumberId)` | `string` |
| `string SendMessageTemplate(string aTo, string aTemplate, string aLanguageCode, string aPhoneNumberId)` | `string` |
| `string SendMessageText(string aTo, string aMessage, string aPhoneNumberId)` | `string` |
| `string SendMessageVideo(string aTo, string aLink, string aPhoneNumberId)` | `string` |
| `string SendTest(string aTo, string aPhoneNumberId)` | `string` |
| `void StartServer()` | `void` |
| `void StopServer()` | `void` |
| `void UploadMedia(string aFileName, string aFileType, string aPhoneNumberId)` | `void` |

