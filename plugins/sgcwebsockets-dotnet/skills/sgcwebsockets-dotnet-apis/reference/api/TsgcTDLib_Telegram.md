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
| `IntPtr Client { get; }` | `IntPtr` |
| `int Id { get; }` | `int` |
| `long MyId { get; }` | `long` |
| `TwsNotifyEvent NotifyEvents { get; set; }` | [TwsNotifyEvent](../types/TwsNotifyEvent.md) |
| `string TDLibVersion { get; }` | `string` |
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
| `void AcceptCall(long aCallId, string aProtocol)` | `void` |
| `void AcceptTermsOfService(string aTermsOfServiceId)` | `void` |
| `void AddChatMember(string aChatId, long aUserId, int aForwardLimit)` | `void` |
| `void AddChatMembers(string aChatId, long[] aUserIds)` | `void` |
| `void AddCustomServerLanguagePack(string aLanguagePackId)` | `void` |
| `void AddFavoriteSticker(string aSticker)` | `void` |
| `void AddLocalMessage(string aChatId, long aSenderUserId, string aReplyToMessageId, bool aDisableNotification, string aInputMessageContent)` | `void` |
| `void AddLogMessage(long aVerbosityLevel, string aText)` | `void` |
| `void AddNetworkStatistics(string aEntry)` | `void` |
| `void AddProxy(string aServer, long aPort, bool aEnable, string aType)` | `void` |
| `void AddProxyHTTP(string aServer, int aPort, string aUserName, string aPassword, bool aHTTPOnly)` | `void` |
| `void AddProxyMTProto(string aServer, int aPort, string aSecret)` | `void` |
| `void AddProxySocks5(string aServer, int aPort, string aUserName, string aPassword)` | `void` |
| `void AddRecentSticker(bool aIsAttached, string aSticker)` | `void` |
| `void AddRecentlyFoundChat(string aChatId)` | `void` |
| `void AddSavedAnimation(string aAnimation)` | `void` |
| `void AddStickerToSet(long aUserId, string aName, string aSticker)` | `void` |
| `void AnswerCallbackQuery(string aCallbackQueryId, string aText, bool aShowAlert, string aURL, long aCacheTime)` | `void` |
| `void AnswerCustomQuery(string aCustomQueryId, string aData)` | `void` |
| `void AnswerInlineQuery(string aInlineQueryId, bool aIsPersonal, string aResults, long aCacheTime, string aNextOffset, string aSwitchPmText, string aSwitchPmParameter)` | `void` |
| `void AnswerPreCheckoutQuery(string aPreCheckoutQueryId, string aErrorMessage)` | `void` |
| `void AnswerShippingQuery(string aShippingQueryId, string aShippingOptions, string aErrorMessage)` | `void` |
| `void BlockUser(long aUserId)` | `void` |
| `void CancelDownloadFile(long aFileId, bool aOnlyIfPending)` | `void` |
| `void CancelUploadFile(long aFileId)` | `void` |
| `void ChangeChatReportSpamState(string aChatId, bool aIsSpamChat)` | `void` |
| `void ChangeImportedContacts(string aContacts)` | `void` |
| `void ChangePhoneNumber(string aPhoneNumber, string aSettings)` | `void` |
| `void ChangeStickerSet(string aSetId, bool aIsInstalled, bool aIsArchived)` | `void` |
| `void CheckAuthenticationBotToken(string aToken)` | `void` |
| `void CheckAuthenticationCode(string aCode)` | `void` |
| `void CheckAuthenticationPassword(string aPassword)` | `void` |
| `void CheckChangePhoneNumberCode(string aCode)` | `void` |
| `void CheckChatInviteLink(string aInviteLink)` | `void` |
| `void CheckChatUsername(string aChatId, string aUserName)` | `void` |
| `void CheckDatabaseEncryptionKey(string aEncryptionKey)` | `void` |
| `void CheckEmailAddressVerificationCode(string aCode)` | `void` |
| `void CheckPhoneNumberConfirmationCode(string aCode)` | `void` |
| `void CheckPhoneNumberVerificationCode(string aCode)` | `void` |
| `void CheckRecoveryEmailAddressCode(string aCode)` | `void` |
| `void CleanFileName(string aFileName)` | `void` |
| `void ClearAllDraftMessages(bool aExcludeSecretChats)` | `void` |
| `void ClearImportedContacts()` | `void` |
| `void ClearRecentStickers(bool aIsAttached)` | `void` |
| `void ClearRecentlyFoundChats()` | `void` |
| `void Close()` | `void` |
| `void CloseChat(string aChatId)` | `void` |
| `void CloseSecretChat(long aSecretChatId)` | `void` |
| `void CreateBasicGroupChat(long aBasicGroupId, bool aForce)` | `void` |
| `void CreateCall(long aUserId, string aProtocol)` | `void` |
| `void CreateNewBasicGroupChat(long[] aUserIds, string aTitle)` | `void` |
| `void CreateNewSecretChat(long aUserId)` | `void` |
| `void CreateNewStickerSet(long aUserId, string aTitle, string aName, bool aIsMasks, string aStickers)` | `void` |
| `void CreateNewSupergroupChat(string aTitle, bool aIsChannel, string aDescription)` | `void` |
| `void CreatePrivateChat(long aUserId, bool aForce)` | `void` |
| `void CreateSecretChat(long aSecretChatId)` | `void` |
| `void CreateSupergroupChat(long aSuperGroupId, bool aForce)` | `void` |
| `void CreateTemporaryPassword(string aPassword, long aValidFor)` | `void` |
| `void DeleteAccount(string aReason)` | `void` |
| `void DeleteChatHistory(string aChatId, bool aRemoveFromChatList, bool aRevoke)` | `void` |
| `void DeleteChatMessagesFromUser(string aChatId, long aUserId)` | `void` |
| `void DeleteChatReplyMarkup(string aChatId, string aMessageId)` | `void` |
| `void DeleteFile(long aFileId)` | `void` |
| `void DeleteLanguagePack(string aLanguagePackId)` | `void` |
| `void DeleteMessages(string aChatId, string aMessageIds, bool aRevoke)` | `void` |
| `void DeletePassportElement(string aType)` | `void` |
| `void DeleteProfilePhoto(string aProfilePhotoId)` | `void` |
| `void DeleteSavedCredentials()` | `void` |
| `void DeleteSavedOrderInfo()` | `void` |
| `void DeleteSupergroup(long aGroupId)` | `void` |
| `void DisableProxy()` | `void` |
| `void DiscardCall(long aCallId, bool aIsDisconnected, long aDuration, string aConnectionId)` | `void` |
| `void DisconnectAllWebsites()` | `void` |
| `void DisconnectWebsite(string aWebsiteId)` | `void` |
| `void DownloadFile(long aFileId, long aPriority, long aOffset, long aLimit, bool aSynchronous)` | `void` |
| `void EditCustomLanguagePackInfo(string aInfo)` | `void` |
| `void EditInlineMessageCaption(string aInlineMessageId, string aReplyMarkup, string aCaption)` | `void` |
| `void EditInlineMessageLiveLocation(string aInlineMessageId, string aReplyMarkup, string aLocation)` | `void` |
| `void EditInlineMessageMedia(string aInlineMessageId, string aReplyMarkup, string aInputMessageContent)` | `void` |
| `void EditInlineMessageReplyMarkup(string aInlineMessageId, string aReplyMarkup)` | `void` |
| `void EditInlineMessageText(string aInlineMessageId, string aReplyMarkup, string aInputMessageContent)` | `void` |
| `void EditMessageCaption(string aChatId, string aMessageId, string aReplyMarkup, string aCaption)` | `void` |
| `void EditMessageLiveLocation(string aChatId, string aMessageId, string aReplyMarkup, string aLocation)` | `void` |
| `void EditMessageMedia(string aChatId, string aMessageId, string aReplyMarkup, string aInputMessageContent)` | `void` |
| `void EditMessageReplyMarkup(string aChatId, string aMessageId, string aReplyMarkup)` | `void` |
| `void EditMessageText(string aChatId, string aMessageId, string aReplyMarkup, string aInputMessageContent)` | `void` |
| `void EditProxy(long aProxyId, string aServer, long aPort, bool aEnable, string aType)` | `void` |
| `void EditTextMessage(string aChatId, string aMessageId, string aText, TsgcTelegramReplyMarkupInlineKeyboard aInlineKeyboard, TsgcTelegramReplyMarkupShowKeyboard aShowKeyboard)` | `void` |
| `void EnableProxy(int aId)` | `void` |
| `void FinishFileGeneration(string aGenerationId, string aError)` | `void` |
| `void ForwardMessages(string aChatId, string aFromChatId, string aMessageIds, bool aDisableNotification, bool aFromBackground, bool aAsAlbum, bool aSendCopy, bool aRemoveCaption)` | `void` |
| `void GenerateChatInviteLink(string aChatId)` | `void` |
| `void GetAccountTtl()` | `void` |
| `void GetActiveLiveLocationMessages()` | `void` |
| `void GetActiveSessions()` | `void` |
| `void GetAllPassportElements(string aPassword)` | `void` |
| `void GetApplicationConfig()` | `void` |
| `void GetArchivedStickerSets(bool aIsMasks, string aOffsetStickerSetId, long aLimit)` | `void` |
| `void GetAttachedStickerSets(long aFileId)` | `void` |
| `void GetAuthorizationState()` | `void` |
| `void GetAutoDownloadSettingsPresets()` | `void` |
| `void GetBackgroundUrl(string aName, string aType)` | `void` |
| `void GetBackgrounds(bool aForDarkTheme)` | `void` |
| `void GetBasicGroup(long aBasicGroupId)` | `void` |
| `void GetBasicGroupFullInfo(long aGroupId)` | `void` |
| `void GetBlockedUsers(long aOffset, long aLimit)` | `void` |
| `void GetCallbackQueryAnswer(string aChatId, string aMessageId, string aPayload)` | `void` |
| `void GetChat(string aChatId)` | `void` |
| `void GetChatAdministrators(string aChatId)` | `void` |
| `void GetChatEventLog(string aChatId, string aQuery, string aFromEventId, long aLimit, string aFilters, long aUserIds)` | `void` |
| `void GetChatHistory(string aChatId, string aFromMessageId, int aOffset, int aLimit)` | `void` |
| `void GetChatMember(string aChatId, long aUserId)` | `void` |
| `void GetChatMessageByDate(string aChatId, long aDate)` | `void` |
| `void GetChatMessageCount(string aChatId, string aFilter, bool aReturnLocal)` | `void` |
| `void GetChatNotificationSettingsExceptions(string aScope, bool aCompareSound)` | `void` |
| `void GetChatPinnedMessage(string aChatId)` | `void` |
| `void GetChatReportSpamState(string aChatId)` | `void` |
| `void GetChatStatisticsUrl(string aChatId, string aParameters, bool aIsDark)` | `void` |
| `void GetChats(int aOffsetOrder, int aOffsetChatId, int aLimit)` | `void` |
| `void GetConnectedWebsites()` | `void` |
| `void GetContacts()` | `void` |
| `void GetCountryCode()` | `void` |
| `void GetCreatedPublicChats()` | `void` |
| `void GetCurrentState()` | `void` |
| `void GetDatabaseStatistics()` | `void` |
| `void GetDeepLinkInfo(string aLink)` | `void` |
| `void GetEmojiSuggestionsUrl(string aLanguageCode)` | `void` |
| `void GetFavoriteStickers()` | `void` |
| `void GetFile(long aFileId)` | `void` |
| `void GetFileDownloadedPrefixSize(long aFileId, long aOffset)` | `void` |
| `void GetFileExtension(string aMimeType)` | `void` |
| `void GetFileMimeType(string aFileName)` | `void` |
| `void GetGameHighScores(string aChatId, string aMessageId, long aUserId)` | `void` |
| `void GetGroupsInCommon(long aUserId, string aOffsetChatId, long aLimit)` | `void` |
| `void GetImportedContactCount()` | `void` |
| `void GetInlineGameHighScores(string aInlineMessageId, long aUserId)` | `void` |
| `void GetInlineQueryResults(long aBotUserId, string aChatId, string aUserLocation, string aQuery, string aOffset)` | `void` |
| `void GetInstalledStickerSets(bool aIsMasks)` | `void` |
| `void GetInviteText()` | `void` |
| `void GetJsonString(string aJsonValue)` | `void` |
| `void GetJsonValue(string aJSON)` | `void` |
| `void GetLanguagePackInfo(string aLanguagePackId)` | `void` |
| `void GetLanguagePackString(string aLanguagePackDatabasePath, string aLocalizationTarget, string aLanguagePackId, string aKey)` | `void` |
| `void GetLanguagePackStrings(string aLanguagePackId, string aKeys)` | `void` |
| `void GetLocalizationTargetInfo(bool aOnlyLocal)` | `void` |
| `void GetLogStream()` | `void` |
| `void GetLogTagVerbosityLevel(string aTag)` | `void` |
| `void GetLogTags()` | `void` |
| `void GetLogVerbosityLevel()` | `void` |
| `void GetMapThumbnailFile(string aLocation, long aZoom, long aWidth, long aHeight, long aScale, string aChatId)` | `void` |
| `void GetMe()` | `void` |
| `void GetMessage(string aChatId, string aMessageId)` | `void` |
| `void GetMessageLink(string aChatId, string aMessageId)` | `void` |
| `void GetMessageLinkInfo(string aURL)` | `void` |
| `void GetMessageLocally(string aChatId, string aMessageId)` | `void` |
| `void GetMessages(string aChatId, string aMessageIds)` | `void` |
| `void GetNetworkStatistics(bool aOnlyCurrent)` | `void` |
| `void GetOption(string aName)` | `void` |
| `void GetPassportAuthorizationForm(long aBotUserId, string aScope, string aPublicKey, string aNonce)` | `void` |
| `void GetPassportAuthorizationFormAvailableElements(long aAutorizationFormId, string aPassword)` | `void` |
| `void GetPassportElement(string aType, string aPassword)` | `void` |
| `void GetPasswordState()` | `void` |
| `void GetPaymentForm(string aChatId, string aMessageId)` | `void` |
| `void GetPaymentReceipt(string aChatId, string aMessageId)` | `void` |
| `void GetPreferredCountryLanguage(string aCountryCode)` | `void` |
| `void GetProxies()` | `void` |
| `void GetProxyLink(long aProxyId)` | `void` |
| `void GetPublicMessageLink(string aChatId, string aMessageId, bool aForAlbum)` | `void` |
| `void GetPushReceiverId(string aPayload)` | `void` |
| `void GetRecentInlineBots()` | `void` |
| `void GetRecentStickers(bool aIsAttached)` | `void` |
| `void GetRecentlyVisitedTMeUrls(string aReferrer)` | `void` |
| `void GetRecoveryEmailAddress(string aPassword)` | `void` |
| `void GetRemoteFile(string aRemoteFileId, string aFileType)` | `void` |
| `void GetRepliedMessage(string aChatId, string aMessageId)` | `void` |
| `void GetSavedAnimations()` | `void` |
| `void GetSavedOrderInfo()` | `void` |
| `void GetScopeNotificationSettings(string aScope)` | `void` |
| `void GetSecretChat(long aSecretChatId)` | `void` |
| `void GetStickerEmojis(string aSticker)` | `void` |
| `void GetStickerSet(string aSetId)` | `void` |
| `void GetStickers(string aEmoji, long aLimit)` | `void` |
| `void GetStorageStatistics(long aChatLimit)` | `void` |
| `void GetStorageStatisticsFast()` | `void` |
| `void GetSupergroup(long aSuperGroupId)` | `void` |
| `void GetSupergroupFullInfo(long aSuperGroupId)` | `void` |
| `void GetSupergroupMembers(long aSuperGroupId, TsgcTelegramSuperGroupMembersFilter aSupergroupMembersFilter, string aSuperGroupMembersQuery, int aOffset, int aLimit)` | `void` |
| `void GetSupportUser()` | `void` |
| `void GetTemporaryPasswordState()` | `void` |
| `void GetTextEntities(string aText)` | `void` |
| `void GetTopChats(string aCategory, long aLimit)` | `void` |
| `void GetTrendingStickerSets()` | `void` |
| `void GetUser(int aUserId)` | `void` |
| `void GetUserFullInfo(long aUserId)` | `void` |
| `void GetUserPrivacySettingRules(string aSetting)` | `void` |
| `void GetUserProfilePhotos(long aUserId, long aOffset, long aLimit)` | `void` |
| `void GetWebPageInstantView(string aURL, bool aForceFull)` | `void` |
| `void GetWebPagePreview(string aText)` | `void` |
| `void ImportContacts(string aContacts)` | `void` |
| `void JoinChat(string aChatId)` | `void` |
| `void JoinChatByInviteLink(string aLink)` | `void` |
| `void LeaveChat(string aChatId)` | `void` |
| `void LogOut()` | `void` |
| `void OpenChat(string aChatId)` | `void` |
| `void OpenMessageContent(string aChatId, string aMessageId)` | `void` |
| `void OptimizeStorage(string aSize, long aTtl, long aCount, long aImmunityDelay, string aFileTypes, string aChatIds, string aExcludeChatIds, long aChatLimit)` | `void` |
| `void ParseTextEntities(string aText, string aParseMode)` | `void` |
| `void PinChatMessage(string aChatId, string aMessageId, bool aDisableNotification)` | `void` |
| `void PingProxy(long aProxyId)` | `void` |
| `void ProcessPushNotification(string aPayload)` | `void` |
| `void ReadAllChatMentions(string aChatId)` | `void` |
| `void ReadFilePart(long aFileId, long aOffset, long aCount)` | `void` |
| `void RecoverAuthenticationPassword(string aRecoveryCode)` | `void` |
| `void RecoverPassword(string aRecoveryCode)` | `void` |
| `void RegisterDevice(string aDeviceToken, long aOtherUserIds)` | `void` |
| `void RegisterUser(string aFirstName, string aLastName)` | `void` |
| `void RemoveBackground(string aBackgroundId)` | `void` |
| `void RemoveContacts(long aUserIds)` | `void` |
| `void RemoveFavoriteSticker(string aSticker)` | `void` |
| `void RemoveNotification(long aNotificationGroupId, long aNotificationId)` | `void` |
| `void RemoveNotificationGroup(long aNotificationGroupId, long aMaxNotificationId)` | `void` |
| `void RemoveProxy(int aId)` | `void` |
| `void RemoveRecentHashtag(string aHashtag)` | `void` |
| `void RemoveRecentSticker(bool aIsAttached, string aSticker)` | `void` |
| `void RemoveRecentlyFoundChat(string aChatId)` | `void` |
| `void RemoveSavedAnimation(string aAnimation)` | `void` |
| `void RemoveStickerFromSet(string aSticker)` | `void` |
| `void RemoveTopChat(string aCategory, string aChatId)` | `void` |
| `void ReorderInstalledStickerSets(bool aIsMasks, string aStickerSetIds)` | `void` |
| `void ReportChat(string aChatId, string aReason, string aMessageIds)` | `void` |
| `void ReportSupergroupSpam(long aSuperGroupId, long aUserId, string aMessageIds)` | `void` |
| `void RequestAuthenticationPasswordRecovery()` | `void` |
| `void RequestPasswordRecovery()` | `void` |
| `void ResendAuthenticationCode()` | `void` |
| `void ResendChangePhoneNumberCode()` | `void` |
| `void ResendEmailAddressVerificationCode()` | `void` |
| `void ResendMessages(string aChatId, string aMessageIds)` | `void` |
| `void ResendPhoneNumberConfirmationCode()` | `void` |
| `void ResendPhoneNumberVerificationCode()` | `void` |
| `void ResendRecoveryEmailAddressCode()` | `void` |
| `void ResetAllNotificationSettings()` | `void` |
| `void ResetBackgrounds()` | `void` |
| `void ResetNetworkStatistics()` | `void` |
| `void SaveApplicationLogEvent(string aType, string aChatId, string aData)` | `void` |
| `void SearchBackground(string aName)` | `void` |
| `void SearchCallMessages(string aFromMessageId, long aLimit, bool aOnlyMissed)` | `void` |
| `void SearchChatMembers(string aChatId, string aQuery, long aLimit, string aFilter)` | `void` |
| `void SearchChatMessages(string aChatId, string aQuery, long aSenderUserId, string aFromMessageId, long aOffset, long aLimit, string aFilter)` | `void` |
| `void SearchChatRecentLocationMessages(string aChatId, long aLimit)` | `void` |
| `void SearchChats(string aQuery, long aLimit)` | `void` |
| `void SearchChatsOnServer(string aQuery, long aLimit)` | `void` |
| `void SearchContacts(string aQuery, long aLimit)` | `void` |
| `void SearchEmojis(string aText, bool aExactMatch)` | `void` |
| `void SearchHashtags(string aPrefix, long aLimit)` | `void` |
| `void SearchInstalledStickerSets(bool aIsMasks, string aQuery, long aLimit)` | `void` |
| `void SearchMessages(string aQuery, long aOffsetDate, string aOffsetChatId, string aOffsetMessageId, long aLimit)` | `void` |
| `void SearchPublicChat(string aUserName)` | `void` |
| `void SearchPublicChats(string aQuery)` | `void` |
| `void SearchSecretMessages(string aChatId, string aQuery, string aFromSearchId, long aLimit, string aFilter)` | `void` |
| `void SearchStickerSet(string aName)` | `void` |
| `void SearchStickerSets(string aQuery)` | `void` |
| `void SearchStickers(string aEmoji, long aLimit)` | `void` |
| `void SendBotStartMessage(long aBotUserId, string aChatId, string aParameter)` | `void` |
| `void SendCallDebugInformation(long aCallId, string aDebugInformation)` | `void` |
| `void SendCallRating(long aCallId, long aRating, string aComment, string aProblems)` | `void` |
| `void SendChatAction(string aChatId, string aAction)` | `void` |
| `void SendChatScreenshotTakenNotification(string aChatId)` | `void` |
| `void SendChatSetTtlMessage(string aChatId, long aTtl)` | `void` |
| `void SendCustomRequest(string aMethod, string aParameters)` | `void` |
| `void SendDocumentMessage(string aChatId, string aFilePath, TsgcTelegramReplyMarkupInlineKeyboard aInlineKeyboard, TsgcTelegramReplyMarkupShowKeyboard aShowKeyboard)` | `void` |
| `void SendEmailAddressVerificationCode(string aEmailAddress)` | `void` |
| `void SendInlineQueryResultMessage(string aChatId, string aReplyToMessageId, bool aDisableNotification, bool aFromBackground, string aQueryId, string aResultId, bool aHideViaBot)` | `void` |
| `void SendInvoiceMessage(string aChatId, TsgcTelegramSendInvoice aInvoice, TsgcTelegramReplyMarkupInlineKeyboard aInlineKeyboard, TsgcTelegramReplyMarkupShowKeyboard aShowKeyboard)` | `void` |
| `void SendMessage(string aChatId, string aReplyToMessageId, bool aDisableNotification, bool aFromBackground, string aReplyMarkup, string aInputMessageContent)` | `void` |
| `void SendMessageAlbum(string aChatId, string aReplyToMessageId, bool aDisableNotification, bool aFromBackground, string aInputMessageContents)` | `void` |
| `void SendPassportAuthorizationForm(long aAutorizationFormId, string aTypes)` | `void` |
| `void SendPaymentForm(string aChatId, string aMessageId, string aOrderInfoId, string aShippingOptionId, string aCredentials)` | `void` |
| `void SendPhoneNumberConfirmationCode(string aHash, string aPhoneNumber, string aSettings)` | `void` |
| `void SendPhoneNumberVerificationCode(string aPhoneNumber, string aSettings)` | `void` |
| `void SendPhotoMessage(string aChatId, string aFilePath, int aWidth, int aHeight, TsgcTelegramReplyMarkupInlineKeyboard aInlineKeyboard, TsgcTelegramReplyMarkupShowKeyboard aShowKeyboard)` | `void` |
| `void SendRichTextMessage(string aChatId, string aText, TsgcTelegramReplyMarkupInlineKeyboard aInlineKeyboard, TsgcTelegramReplyMarkupShowKeyboard aShowKeyboard, long aReplyToID)` | `void` |
| `void SendTextMessage(string aChatId, string aText, TsgcTelegramReplyMarkupInlineKeyboard aInlineKeyboard, TsgcTelegramReplyMarkupShowKeyboard aShowKeyboard)` | `void` |
| `void SendVideoMessage(string aChatId, string aFilePath, int aWidth, int aHeight, long aDuration, TsgcTelegramReplyMarkupInlineKeyboard aInlineKeyboard, TsgcTelegramReplyMarkupShowKeyboard aShowKeyboard)` | `void` |
| `void SetAccountTtl(string aTtl)` | `void` |
| `void SetAlarm(string aSeconds)` | `void` |
| `void SetAuthenticationCode(string aCode)` | `void` |
| `void SetAuthenticationPassword(string aPassword)` | `void` |
| `void SetAuthenticationPhoneNumber(string aPhoneNumber, string aSettings)` | `void` |
| `void SetAutoDownloadSettings(string aSettings, string aType)` | `void` |
| `void SetBackground(string aBackground, string aType, bool aForDarkTheme)` | `void` |
| `void SetBio(string aBio)` | `void` |
| `void SetBotUpdatesStatus(long aPendingUpdateCount, string aErrorMessage)` | `void` |
| `void SetChatClientData(string aChatId, string aClientData)` | `void` |
| `void SetChatDescription(string aChatId, string aDescription)` | `void` |
| `void SetChatDraftMessage(string aChatId, string aDraftMessage)` | `void` |
| `void SetChatMemberStatus(string aChatId, long aUserId, string aStatus)` | `void` |
| `void SetChatNotificationSettings(string aChatId, string aNotificationSettings)` | `void` |
| `void SetChatPermissions(string aChatId, string aPermissions)` | `void` |
| `void SetChatPhoto(string aChatId, string aPhoto)` | `void` |
| `void SetChatTitle(string aChatId, string aTitle)` | `void` |
| `void SetCustomLanguagePack(string aInfo, string aStrings)` | `void` |
| `void SetCustomLanguagePackString(string aLanguagePackId, string aNewString)` | `void` |
| `void SetDatabaseEncryptionKey(string aNewEncryptionKey)` | `void` |
| `void SetFileGenerationProgress(string aGenerationId, long aExpectedSize, long aLocalPrefixSize)` | `void` |
| `void SetFirstLastName(string aFirstName, string aLastName)` | `void` |
| `void SetGameScore(string aChatId, string aMessageId, bool aEditMessage, long aUserId, long aScore, bool aForce)` | `void` |
| `void SetInlineGameScore(string aInlineMessageId, bool aEditMessage, long aUserId, long aScore, bool aForce)` | `void` |
| `void SetLogStream(string aLogStream)` | `void` |
| `void SetLogTagVerbosityLevel(string aTag, long aNewVerbosityLevel)` | `void` |
| `void SetLogVerbosityLevel(long aNewVerbosityLevel)` | `void` |
| `void SetName_(string aFirstName, string aLastName)` | `void` |
| `void SetNetworkType(string aType)` | `void` |
| `void SetOption(string aName, string aValue)` | `void` |
| `void SetPassportElement(string aElement, string aPassword)` | `void` |
| `void SetPassportElementErrors(long aUserId, string aErrors)` | `void` |
| `void SetPassword(string aOldPassword, string aNewPassword, string aNewHint, bool aSetRecoveryEmailAddress, string aNewRecoveryEmailAddress)` | `void` |
| `void SetPinnedChats(string aChatIds)` | `void` |
| `void SetPollAnswer(string aChatId, string aMessageId, long aOptionIds)` | `void` |
| `void SetProfilePhoto(string aPhoto)` | `void` |
| `void SetRecoveryEmailAddress(string aPassword, string aNewRecoveryEmailAddress)` | `void` |
| `void SetScopeNotificationSettings(string aScope, string aNotificationSettings)` | `void` |
| `void SetStickerPositionInSet(string aSticker, long aPosition)` | `void` |
| `void SetSupergroupStickerSet(long aSuperGroupId, string aStickerSetId)` | `void` |
| `void SetSupergroupUsername(long aSuperGroupId, string aUserName)` | `void` |
| `void SetTdlibParameters(string aParameters)` | `void` |
| `void SetUserPrivacySettingRules(string aSetting, string aRules)` | `void` |
| `void SetUsername(string aUserName)` | `void` |
| `void StopPoll(string aChatId, string aMessageId, string aReplyMarkup)` | `void` |
| `void SynchronizeLanguagePack(string aLanguagePackId)` | `void` |
| `void TDLibSend(string aRequest)` | `void` |
| `void TerminateAllOtherSessions()` | `void` |
| `void TerminateSession(string aSessionId)` | `void` |
| `void TestCallBytes(string aX)` | `void` |
| `void TestCallEmpty()` | `void` |
| `void TestCallString(string aX)` | `void` |
| `void TestCallVectorInt(long aX)` | `void` |
| `void TestCallVectorIntObject(string aX)` | `void` |
| `void TestCallVectorString(string aX)` | `void` |
| `void TestCallVectorStringObject(string aX)` | `void` |
| `void TestGetDifference()` | `void` |
| `void TestNetwork()` | `void` |
| `void TestProxy(string aServer, long aPort, string aType)` | `void` |
| `void TestReturnError(string aError)` | `void` |
| `void TestSquareInt(long aX)` | `void` |
| `void TestUseUpdate()` | `void` |
| `void ToggleChatDefaultDisableNotification(string aChatId, bool aDefaultDisableNotification)` | `void` |
| `void ToggleChatIsMarkedAsUnread(string aChatId, bool aIsMarkedAsUnread)` | `void` |
| `void ToggleChatIsPinned(string aChatId, bool aIsPinned)` | `void` |
| `void ToggleSupergroupIsAllHistoryAvailable(long aSuperGroupId, bool aIsAllHistoryAvailable)` | `void` |
| `void ToggleSupergroupSignMessages(long aSuperGroupId, bool aSignMessages)` | `void` |
| `void UnblockUser(long aUserId)` | `void` |
| `void UnpinChatMessage(string aChatId)` | `void` |
| `void UpgradeBasicGroupChatToSupergroupChat(string aChatId)` | `void` |
| `void UploadFile(string aFile, string aFileType, long aPriority)` | `void` |
| `void UploadStickerFile(long aUserId, string aPngSticker)` | `void` |
| `void ValidateOrderInfo(string aChatId, string aMessageId, string aOrderInfo, bool aAllowSave)` | `void` |
| `void ViewMessage(string aChatId, string aMessageId, bool aForceRead)` | `void` |
| `void ViewMessages(string aChatId, string aMessageIds, bool aForceRead)` | `void` |
| `void ViewTrendingStickerSets(string aStickerSetIds)` | `void` |
| `void WriteGeneratedFilePart(string aGenerationId, long aOffset, string aData)` | `void` |
| `void _Destroy()` | `void` |
| `void getChatSponsoredMessage(string aChatId)` | `void` |

