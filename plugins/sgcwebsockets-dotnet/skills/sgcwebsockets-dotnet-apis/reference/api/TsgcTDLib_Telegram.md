# TsgcTDLib_Telegram

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcLibs

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `bool Active { get; set; }` | `bool` |
| `string ID { get; set; }` | `string` |
| `SynchronizationContext MainThreadContext { get; set; }` | `SynchronizationContext` |
| `TwsNotifyEvent NotifyEvents { get; set; }` | [TwsNotifyEvent](../types/TwsNotifyEvent.md) |
| `TsgcTelegram_Options Telegram { get; set; }` | [TsgcTelegram_Options](../types/TsgcTelegram_Options.md) |
| `string Version { get; }` | `string` |

## Events

| Event | Handler |
| --- | --- |
| `OnAuthenticationCode` | [TsgcTelegramAuthenticationCodeEvent](../types/TsgcTelegramAuthenticationCodeEvent.md) |
| `OnAuthenticationPassword` | [TsgcTelegramAuthenticationPasswordEvent](../types/TsgcTelegramAuthenticationPasswordEvent.md) |
| `OnAuthorizationStatus` | [TsgcTelegramAuthorizationStatusEvent](../types/TsgcTelegramAuthorizationStatusEvent.md) |
| `OnBeforeReadEvent` | [TsgcTelegramBeforeReadEvent](../types/TsgcTelegramBeforeReadEvent.md) |
| `OnConnectionStatus` | [TsgcTelegramConnectionStatusEvent](../types/TsgcTelegramConnectionStatusEvent.md) |
| `OnEvent` | [TsgcTelegramEventEvent](../types/TsgcTelegramEventEvent.md) |
| `OnException` | [TsgcTelegramExceptionEvent](../types/TsgcTelegramExceptionEvent.md) |
| `OnMessageDocument` | [TsgcTelegramMessageDocumentEvent](../types/TsgcTelegramMessageDocumentEvent.md) |
| `OnMessagePhoto` | [TsgcTelegramMessagePhotoEvent](../types/TsgcTelegramMessagePhotoEvent.md) |
| `OnMessageSponsored` | [TsgcTelegramMessageSponsoredEvent](../types/TsgcTelegramMessageSponsoredEvent.md) |
| `OnMessageText` | [TsgcTelegramMessageTextEvent](../types/TsgcTelegramMessageTextEvent.md) |
| `OnMessageVideo` | [TsgcTelegramMessageVideoEvent](../types/TsgcTelegramMessageVideoEvent.md) |
| `OnNewCallbackQuery` | [TsgcTelegramNewCallbackQueryEvent](../types/TsgcTelegramNewCallbackQueryEvent.md) |
| `OnNewChat` | [TsgcTelegramNewChatEvent](../types/TsgcTelegramNewChatEvent.md) |
| `OnRegisterUser` | [TsgcTelegramRegisterUserEvent](../types/TsgcTelegramRegisterUserEvent.md) |

## Methods

| Method | Returns |
| --- | --- |
| `void AddChatMember(string aChatId, long aUserId, int aForwardLimit)` | `void` |
| `void AddChatMembers(string aChatId, string aUserIds)` | `void` |
| `void AddProxyHTTP(string aServer, int aPort, string aUserName, string aPassword, bool aHTTPOnly)` | `void` |
| `void AddProxyMTProto(string aServer, int aPort, string aSecret)` | `void` |
| `void AddProxySocks5(string aServer, int aPort, string aUserName, string aPassword)` | `void` |
| `void CreateNewBasicGroupChat(string aUserIds, string aTitle)` | `void` |
| `void CreateNewSecretChat(long aUserId)` | `void` |
| `void CreateNewSupergroupChat(string aTitle, bool aIsChannel, string aDescription)` | `void` |
| `void CreatePrivateChat(long aUserId, bool aForce)` | `void` |
| `void DeleteSupergroup(long aGroupId)` | `void` |
| `void DisableProxy()` | `void` |
| `void EnableProxy(int aId)` | `void` |
| `void GetBasicGroupFullInfo(long aGroupId)` | `void` |
| `void GetChat(string aChatId)` | `void` |
| `void GetChatHistory(string aChatId, string aFromMessageId, int aOffset, int aLimit)` | `void` |
| `void GetChatMember(string aChatId, long aUserId)` | `void` |
| `void GetChatSponsoredMessage(string aChatId)` | `void` |
| `void GetChats(int aOffsetOrder, int aOffsetChatId, int aLimit)` | `void` |
| `void GetProxies()` | `void` |
| `void GetSupergroupMembers(long aSuperGroupId, TsgcTelegramSuperGroupMembersFilter aSupergroupMembersFilter, string aSupergroupMembersQuery, int aOffset, int aLimit)` | `void` |
| `void GetUser(int aUserId)` | `void` |
| `void JoinChatByInviteLink(string aLink)` | `void` |
| `void LogOut()` | `void` |
| `void RemoveProxy(int aId)` | `void` |
| `void SendDocumentMessage(string aChatId, string aFilePath, TsgcTelegramReplyMarkupInlineKeyboard aInlineKeyboard, TsgcTelegramReplyMarkupShowKeyboard aShowKeyboard)` | `void` |
| `void SendInvoiceMessage(string aChatId, TsgcTelegramSendInvoice aInvoice, TsgcTelegramReplyMarkupInlineKeyboard aInlineKeyboard, TsgcTelegramReplyMarkupShowKeyboard aShowKeyboard)` | `void` |
| `void SendPhotoMessage(string aChatId, string aFilePath, int aWidth, int aHeight, TsgcTelegramReplyMarkupInlineKeyboard aInlineKeyboard, TsgcTelegramReplyMarkupShowKeyboard aShowKeyboard)` | `void` |
| `void SendRichTextMessage(string aChatId, string aText, TsgcTelegramReplyMarkupInlineKeyboard aInlineKeyboard, TsgcTelegramReplyMarkupShowKeyboard aShowKeyboard)` | `void` |
| `void SendTextMessage(string aChatId, string aText, TsgcTelegramReplyMarkupInlineKeyboard aInlineKeyboard, TsgcTelegramReplyMarkupShowKeyboard aShowKeyboard)` | `void` |
| `void SendVideoMessage(string aChatId, string aFilePath, int aWidth, int aHeight, long aDuration, TsgcTelegramReplyMarkupInlineKeyboard aInlineKeyboard, TsgcTelegramReplyMarkupShowKeyboard aShowKeyboard)` | `void` |
| `void TDLibSend(string aRequest)` | `void` |
| `void ViewMessage(string aChatId, string aMessageId, bool aForceRead)` | `void` |

