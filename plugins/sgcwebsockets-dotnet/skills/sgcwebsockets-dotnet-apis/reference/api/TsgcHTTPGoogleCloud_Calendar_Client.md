# TsgcHTTPGoogleCloud_Calendar_Client

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcHTTP

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `TsgcGoogleCalendarList Calendars { get; set; }` | [TsgcGoogleCalendarList](../types/TsgcGoogleCalendarList.md) |
| `TsgcHTTP_Google_Cloud_Options GoogleCloudOptions { get; set; }` | [TsgcHTTP_Google_Cloud_Options](../types/TsgcHTTP_Google_Cloud_Options.md) |
| `string LastError { get; }` | `string` |
| `TsgcGoogleCloudLogFile LogFile { get; set; }` | [TsgcGoogleCloudLogFile](../types/TsgcGoogleCloudLogFile.md) |
| `int MaxChunkSize { get; set; }` | `int` |
| `long MaxResponseSize { get; set; }` | `long` |
| `bool NoInsecureRedirect { get; set; }` | `bool` |
| `TwsNotifyEvent NotifyEvents { get; set; }` | [TwsNotifyEvent](../types/TwsNotifyEvent.md) |
| `bool QueueMessages { get; set; }` | `bool` |
| `int ReadTimeout { get; set; }` | `int` |
| `bool RejectPublicSuffixCookies { get; set; }` | `bool` |
| `TsgcGoogleCalendarScopes Scopes { get; set; }` | [TsgcGoogleCalendarScopes](../types/TsgcGoogleCalendarScopes.md) |
| `bool StripAuthOnCrossHostRedirect { get; set; }` | `bool` |
| `TsgcHTTPTLS_Options TLSOptions { get; set; }` | [TsgcHTTPTLS_Options](../types/TsgcHTTPTLS_Options.md) |
| `bool UseChunkedTransferEncoding { get; set; }` | `bool` |
| `bool UseExpect100Continue { get; set; }` | `bool` |

## Events

| Event | Handler |
| --- | --- |
| `OnAuthToken` | [TsgcOnAuthToken](../types/TsgcOnAuthToken.md) |
| `OnAuthTokenError` | [TsgcOnAuthTokenError](../types/TsgcOnAuthTokenError.md) |
| `OnBinary` | [TsgcWSBinaryEvent](../types/TsgcWSBinaryEvent.md) |
| `OnConnect` | [TsgcWSConnectEvent](../types/TsgcWSConnectEvent.md) |
| `OnDisconnect` | [TsgcWSDisconnectEvent](../types/TsgcWSDisconnectEvent.md) |
| `OnError` | [TsgcGoogleCalendarErrorEvent](../types/TsgcGoogleCalendarErrorEvent.md) |
| `OnException` | [TsgcExceptionEvent](../types/TsgcExceptionEvent.md) |
| `OnFragmented` | [TsgcWSFragmentedEvent](../types/TsgcWSFragmentedEvent.md) |
| `OnGetCalendar` | [TsgcGoogleCalendarEvent](../types/TsgcGoogleCalendarEvent.md) |
| `OnGetCalendarEvent` | [TsgcGoogleCalendarGetEventEvent](../types/TsgcGoogleCalendarGetEventEvent.md) |
| `OnMessage` | [TsgcWSMessageEvent](../types/TsgcWSMessageEvent.md) |
| `OnQueueDrained` | [TsgcWSQueueDrainedEvent](../types/TsgcWSQueueDrainedEvent.md) |
| `OnSendBufferFull` | [TsgcWSSendBufferFullEvent](../types/TsgcWSSendBufferFullEvent.md) |

## Methods

| Method | Returns |
| --- | --- |
| `string ACL_Delete(string aCalendarId, string aRuleId)` | `string` |
| `string ACL_Get(string aCalendarId, string aRuleId)` | `string` |
| `string ACL_Insert(string aCalendarId, TsgcGoogleCalendarResource_ACL aResource, bool aSendNotifications)` | `string` |
| `string ACL_List(string aCalendarId, int aMaxResults, string aPageToken, bool aShowDeleted, string aSyncToken)` | `string` |
| `string ACL_Patch(string aCalendarId, string aRuleId, TsgcGoogleCalendarResource_ACL aResource, bool aSendNotifications)` | `string` |
| `string ACL_Update(string aCalendarId, string aRuleId, TsgcGoogleCalendarResource_ACL aResource, bool aSendNotifications)` | `string` |
| `string ACL_Watch(string aCalendarId, TsgcGoogleCalendarWatch aWatch)` | `string` |
| `string CalendarList_Delete(string aCalendarId)` | `string` |
| `string CalendarList_Get(string aCalendarId)` | `string` |
| `string CalendarList_Insert(TsgcGoogleCalendarResource_CalendarList aResource, bool aColorRgbFormat)` | `string` |
| `string CalendarList_List(int aMaxResults, string aMinAccessRole, string aPageToken, bool aShowDeleted, bool aShowHidden, string aSyncToken)` | `string` |
| `string CalendarList_Patch(string aCalendarId, TsgcGoogleCalendarResource_CalendarList aResource, bool aColorRgbFormat)` | `string` |
| `string CalendarList_Update(string aCalendarId, TsgcGoogleCalendarResource_CalendarList aResource, bool aColorRgbFormat)` | `string` |
| `string CalendarList_Watch(TsgcGoogleCalendarWatch aWatch)` | `string` |
| `string Calendar_Clear(string aCalendarId)` | `string` |
| `string Calendar_Delete(string aCalendarId)` | `string` |
| `string Calendar_Get(string aCalendarId)` | `string` |
| `string Calendar_Insert(TsgcGoogleCalendarResource_Calendar aResource)` | `string` |
| `string Calendar_Patch(string aCalendarId, TsgcGoogleCalendarResource_Calendar aResource)` | `string` |
| `string Calendar_Update(string aCalendarId, TsgcGoogleCalendarResource_Calendar aResource)` | `string` |
| `string Channel_Stop(string aId, string aResourceId, string aToken)` | `string` |
| `void Clear()` | `void` |
| `string Color_Get()` | `string` |
| `bool DeleteCalendar(string aId)` | `bool` |
| `bool DeleteEvent(string aCalendarId, string aEventId)` | `bool` |
| `void Dispose()` | `void` |
| `string Event_Delete(string aCalendarId, string aEventId, bool aSendNotifications, string aSendUpdates)` | `string` |
| `string Event_Get(string aCalendarId, string aEventId, int aMaxAttendees, string aTimeZone)` | `string` |
| `string Event_Import(string aCalendarId, TsgcGoogleCalendarResource_Event aResource, int aConferenceDataVersion, bool aSupportsAttachments)` | `string` |
| `string Event_Insert(string aCalendarId, TsgcGoogleCalendarResource_Event aResource, int aConferenceDataVersion, int aMaxAttendees, string aSendUpdates, bool aSupportsAttachments)` | `string` |
| `string Event_Instances(string aCalendarId, string aEventId, int aMaxAttendees, int aMaxResults, string aOriginalStart, string aPageToken, bool aShowDeleted, DateTime aTimeMax, DateTime aTimeMin, string aTimeZone)` | `string` |
| `string Event_List(string aCalendarId, string aICalUID, int aMaxAttendees, int aMaxResults, string aOrderBy, string aPageToken, string aPrivateExtendedProperty, string aQ, string aSharedExtendedProperty, bool aShowDeleted, bool aShowHiddenInvitations, bool aSingleEvents, string aSyncToken, DateTime aTimeMax, DateTime aTimeMin, string aTimeZone, DateTime aUpdatedMin)` | `string` |
| `string Event_Move(string aCalendarId, string aEventId, string aDestination, string aSendUpdates)` | `string` |
| `string Event_Patch(string aCalendarId, string aEventId, TsgcGoogleCalendarResource_Event aResource, int aConferenceDataVersion, int aMaxAttendees, string aSendUpdates, bool aSupportsAttachments)` | `string` |
| `string Event_QuickAdd(string aCalendarId, string aText, string aSendUpdates)` | `string` |
| `string Event_Update(string aCalendarId, string aEventId, TsgcGoogleCalendarResource_Event aResource, int aConferenceDataVersion, int aMaxAttendees, string aSendUpdates, bool aSupportsAttachments)` | `string` |
| `string Event_Watch(string aCalendarId, TsgcGoogleCalendarWatch aWatch)` | `string` |
| `string Freebusy_Query(List<string> aItems, DateTime aTimeMin, DateTime aTimeMax, string aTimeZone, int aGroupExpansionMax, int aCalendarExpansionMax)` | `string` |
| `bool LoadCalendars(string aPageToken, string aSyncToken, bool aClear)` | `bool` |
| `bool LoadCalendarsChanged(string aSyncToken)` | `bool` |
| `bool LoadEvents(string aCalendarId, TsgcGoogleCalendarEventListOrdered aOrderBy)` | `bool` |
| `bool LoadEvents(string aCalendarId, DateTime aDateFrom, DateTime aDateTo, TsgcGoogleCalendarEventListOrdered aOrderBy, string aPageToken, string aSyncToken, bool aClear)` | `bool` |
| `bool LoadEventsChanged(string aCalendarId, string aSyncToken)` | `bool` |
| `void LoadSettingsFromFile(string aFileName)` | `void` |
| `string NewCalendar(string aSummary)` | `string` |
| `string NewEvent(string aCalendarId, TsgcGoogleCalendarEventItem aResource)` | `string` |
| `void QueueClear()` | `void` |
| `bool RefreshToken(string aToken)` | `bool` |
| `void SetNotifyEvents(TwsNotifyEvent Value)` | `void` |
| `string Settings_Get(string aSetting)` | `string` |
| `string Settings_List(int aMaxResults, string aPageToken, string aSyncToken)` | `string` |
| `string Settings_Watch(TsgcGoogleCalendarWatch aWatch)` | `string` |
| `bool UpdateCalendar(TsgcGoogleCalendarItem aResource)` | `bool` |
| `bool UpdateEvent(string aCalendarId, TsgcGoogleCalendarEventItem aResource)` | `bool` |

