# TsgcHTTPGoogleCloud_Calendar_Client

unit: sgcHTTP
Edition: Standard

Add `sgcHTTP` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `GoogleCloudOptions: TsgcHTTP_Google_Cloud_Options` | [TsgcHTTP_Google_Cloud_Options](../types/TsgcHTTP_Google_Cloud_Options.md) | `__property TsgcHTTP_Google_Cloud_Options * GoogleCloudOptions;` |
| `LogFile: TsgcGoogleCloudLogFile` | [TsgcGoogleCloudLogFile](../types/TsgcGoogleCloudLogFile.md) | `__property TsgcGoogleCloudLogFile * LogFile;` |
| `Scopes: TsgcGoogleCalendarScopes` | [TsgcGoogleCalendarScopes](../types/TsgcGoogleCalendarScopes.md) | `__property TsgcGoogleCalendarScopes * Scopes;` |
| `TLSOptions: TsgcHTTPTLS_Options` | [TsgcHTTPTLS_Options](../types/TsgcHTTPTLS_Options.md) | `__property TsgcHTTPTLS_Options * TLSOptions;` |
| `Version: String (read-only)` | `String` | `__property UnicodeString Version /* read-only */;` |
| `Calendars: TsgcGoogleCalendarList` | [TsgcGoogleCalendarList](../types/TsgcGoogleCalendarList.md) | `__property TsgcGoogleCalendarList * Calendars;` |
| `StripAuthOnCrossHostRedirect: Boolean` | `Boolean` | `__property bool StripAuthOnCrossHostRedirect;` |
| `NoInsecureRedirect: Boolean` | `Boolean` | `__property bool NoInsecureRedirect;` |
| `MaxChunkSize: Integer` | `Integer` | `__property int MaxChunkSize;` |
| `RejectPublicSuffixCookies: Boolean` | `Boolean` | `__property bool RejectPublicSuffixCookies;` |
| `UseExpect100Continue: Boolean` | `Boolean` | `__property bool UseExpect100Continue;` |
| `UseChunkedTransferEncoding: Boolean` | `Boolean` | `__property bool UseChunkedTransferEncoding;` |
| `MaxResponseSize: Int64` | `Int64` | `__property long long MaxResponseSize;` |

## Events

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `OnAuthToken: TsgcOnAuthToken` | [TsgcOnAuthToken](../types/TsgcOnAuthToken.md) | `__property TsgcOnAuthToken OnAuthToken;` |
| `OnAuthTokenError: TsgcOnAuthTokenError` | [TsgcOnAuthTokenError](../types/TsgcOnAuthTokenError.md) | `__property TsgcOnAuthTokenError OnAuthTokenError;` |
| `OnGetCalendar: TsgcGoogleCalendarEvent` | [TsgcGoogleCalendarEvent](../types/TsgcGoogleCalendarEvent.md) | `__property TsgcGoogleCalendarEvent OnGetCalendar;` |
| `OnGetCalendarEvent: TsgcGoogleCalendarGetEventEvent` | [TsgcGoogleCalendarGetEventEvent](../types/TsgcGoogleCalendarGetEventEvent.md) | `__property TsgcGoogleCalendarGetEventEvent OnGetCalendarEvent;` |
| `OnError: TsgcGoogleCalendarErrorEvent` | [TsgcGoogleCalendarErrorEvent](../types/TsgcGoogleCalendarErrorEvent.md) | `__property TsgcGoogleCalendarErrorEvent OnError;` |

## Methods

Delphi

```pascal
function NewCalendar(const aSummary: String): string;
function LoadCalendars(aPageToken: string = ''; aSyncToken: string = ''; aClear: Boolean = True): Boolean;
function LoadCalendarsChanged(aSyncToken: string): Boolean;
function DeleteCalendar(const aId: string): Boolean;
function UpdateCalendar(const aResource: TsgcGoogleCalendarItem): Boolean;
function NewEvent(const aCalendarId: string; const aResource: TsgcGoogleCalendarEventItem): string;
function LoadEvents(const aCalendarId: string; aOrderBy: TsgcGoogleCalendarEventListOrdered = gceoStartTime): Boolean;
function LoadEvents(const aCalendarId: string; aDateFrom, aDateTo: TDateTime; aOrderBy: TsgcGoogleCalendarEventListOrdered = gceoStartTime; aPageToken: String = ''; aSyncToken: string = ''; aClear: Boolean = True): Boolean;
function LoadEventsChanged(const aCalendarId: string; aSyncToken: string): Boolean;
function UpdateEvent(const aCalendarId: string; const aResource: TsgcGoogleCalendarEventItem): Boolean;
function DeleteEvent(const aCalendarId: string; const aEventId: string): Boolean;
function ACL_Delete(const aCalendarId, aRuleId: String): String;
function ACL_Get(const aCalendarId, aRuleId: String): String;
function ACL_Insert(const aCalendarId: String; const aResource: TsgcGoogleCalendarResource_ACL; aSendNotifications: Boolean = True): String;
function ACL_List(const aCalendarId: String; aMaxResults: Integer = 100; aPageToken: String = ''; aShowDeleted: Boolean = False; aSyncToken: String = ''): String;
function ACL_Patch(const aCalendarId, aRuleId: String; const aResource: TsgcGoogleCalendarResource_ACL; aSendNotifications: Boolean = True): String;
function ACL_Update(const aCalendarId, aRuleId: String; const aResource: TsgcGoogleCalendarResource_ACL; aSendNotifications: Boolean = True): String;
function ACL_Watch(const aCalendarId: String; const aWatch: TsgcGoogleCalendarWatch): String;
function CalendarList_Delete(const aCalendarId: string): string;
function CalendarList_Get(const aCalendarId: string): string;
function CalendarList_Insert(const aResource: TsgcGoogleCalendarResource_CalendarList; aColorRgbFormat: Boolean = False): string;
function CalendarList_List(aMaxResults: Integer = 250; aMinAccessRole: string = ''; aPageToken: string = ''; aShowDeleted: Boolean = False; aShowHidden: Boolean = False; aSyncToken: string = ''): string;
function CalendarList_Patch(const aCalendarId: string; const aResource: TsgcGoogleCalendarResource_CalendarList; aColorRgbFormat: Boolean = False): string;
function CalendarList_Update(const aCalendarId: string; const aResource: TsgcGoogleCalendarResource_CalendarList; aColorRgbFormat: Boolean = False): string;
function CalendarList_Watch(const aWatch: TsgcGoogleCalendarWatch): string;
function Calendar_Clear(const aCalendarId: string): string;
function Calendar_Delete(const aCalendarId: string): string;
function Calendar_Get(const aCalendarId: string): string;
function Calendar_Insert(const aResource: TsgcGoogleCalendarResource_Calendar): string;
function Calendar_Patch(const aCalendarId: string; const aResource: TsgcGoogleCalendarResource_Calendar): string;
function Calendar_Update(const aCalendarId: string; const aResource: TsgcGoogleCalendarResource_Calendar): string;
function Channel_Stop(const aId, aResourceId: string; const aToken: string = ''): string;
function Color_Get: string;
function Event_Delete(const aCalendarId, aEventId: string; aSendNotifications: Boolean = False; const aSendUpdates: string = 'all'): string;
function Event_Get(const aCalendarId, aEventId: string; aMaxAttendees: Integer = 0; const aTimeZone: String = ''): string;
function Event_Import(const aCalendarId: string; const aResource: TsgcGoogleCalendarResource_Event; aConferenceDataVersion: Integer = 0; aSupportsAttachments: Boolean = False): string;
function Event_Insert(const aCalendarId: string; const aResource: TsgcGoogleCalendarResource_Event; aConferenceDataVersion: Integer = 0; aMaxAttendees: Integer = 0; const aSendUpdates: string = 'all'; aSupportsAttachments: Boolean = False): string;
function Event_Instances(const aCalendarId, aEventId: string; aMaxAttendees: Integer = 0; aMaxResults: Integer = 250; const aOriginalStart: string = ''; const aPageToken: string = ''; aShowDeleted: Boolean = False; aTimeMax: TDateTime = 0; aTimeMin: TDateTime = 0; const aTimeZone: String = ''): string;
function Event_List(const aCalendarId: string; aICalUID: string = ''; aMaxAttendees: Integer = 0; aMaxResults: Integer = 250; const aOrderBy: string = ''; const aPageToken: string = ''; const aPrivateExtendedProperty: string = ''; const aQ: string = ''; const aSharedExtendedProperty: string = ''; aShowDeleted: Boolean = False; aShowHiddenInvitations: Boolean = False; aSingleEvents: Boolean = False; aSyncToken: string = ''; aTimeMax: TDateTime = 0; aTimeMin: TDateTime = 0; const aTimeZone: String = ''; aUpdatedMin: TDateTime = 0): string;
function Event_Move(const aCalendarId, aEventId, aDestination: string; const aSendUpdates: string = 'all'): string;
function Event_Patch(const aCalendarId, aEventId: string; const aResource: TsgcGoogleCalendarResource_Event; aConferenceDataVersion: Integer = 0; aMaxAttendees: Integer = 0; const aSendUpdates: string = 'all'; aSupportsAttachments: Boolean = False): string;
function Event_QuickAdd(const aCalendarId, aText: string; const aSendUpdates: string = 'all'): string;
function Event_Update(const aCalendarId, aEventId: string; const aResource: TsgcGoogleCalendarResource_Event; aConferenceDataVersion: Integer = 0; aMaxAttendees: Integer = 0; const aSendUpdates: string = 'all'; aSupportsAttachments: Boolean = False): string;
function Event_Watch(const aCalendarId: string; const aWatch: TsgcGoogleCalendarWatch): string;
function Freebusy_Query(const aItems: TStrings; aTimeMin, aTimeMax: TDateTime; const aTimeZone: String = ''; aGroupExpansionMax: Integer = 0; aCalendarExpansionMax: Integer = 0): string;
function Settings_Get(const aSetting: string): string;
function Settings_List(aMaxResults: Integer = 0; const aPageToken: string = ''; const aSyncToken: string = ''): string;
function Settings_Watch(const aWatch: TsgcGoogleCalendarWatch): string;
procedure LoadSettingsFromFile(const aFileName: String);
procedure Clear;
function RefreshToken(const aToken: string): Boolean;
```

C++Builder

```cpp
UnicodeString __fastcall NewCalendar(const UnicodeString aSummary);
bool __fastcall LoadCalendars(UnicodeString aPageToken = '', UnicodeString aSyncToken = '', bool aClear = True);
bool __fastcall LoadCalendarsChanged(UnicodeString aSyncToken);
bool __fastcall DeleteCalendar(const UnicodeString aId);
bool __fastcall UpdateCalendar(TsgcGoogleCalendarItem * const aResource);
UnicodeString __fastcall NewEvent(const UnicodeString aCalendarId, TsgcGoogleCalendarEventItem * const aResource);
bool __fastcall LoadEvents(const UnicodeString aCalendarId, TsgcGoogleCalendarEventListOrdered aOrderBy = gceoStartTime);
bool __fastcall LoadEvents(const UnicodeString aCalendarId, System::TDateTime aDateFrom, System::TDateTime aDateTo, TsgcGoogleCalendarEventListOrdered aOrderBy = gceoStartTime, UnicodeString aPageToken = '', UnicodeString aSyncToken = '', bool aClear = True);
bool __fastcall LoadEventsChanged(const UnicodeString aCalendarId, UnicodeString aSyncToken);
bool __fastcall UpdateEvent(const UnicodeString aCalendarId, TsgcGoogleCalendarEventItem * const aResource);
bool __fastcall DeleteEvent(const UnicodeString aCalendarId, const UnicodeString aEventId);
UnicodeString __fastcall ACL_Delete(const UnicodeString aCalendarId, const UnicodeString aRuleId);
UnicodeString __fastcall ACL_Get(const UnicodeString aCalendarId, const UnicodeString aRuleId);
UnicodeString __fastcall ACL_Insert(const UnicodeString aCalendarId, TsgcGoogleCalendarResource_ACL * const aResource, bool aSendNotifications = True);
UnicodeString __fastcall ACL_List(const UnicodeString aCalendarId, int aMaxResults = 100, UnicodeString aPageToken = '', bool aShowDeleted = False, UnicodeString aSyncToken = '');
UnicodeString __fastcall ACL_Patch(const UnicodeString aCalendarId, const UnicodeString aRuleId, TsgcGoogleCalendarResource_ACL * const aResource, bool aSendNotifications = True);
UnicodeString __fastcall ACL_Update(const UnicodeString aCalendarId, const UnicodeString aRuleId, TsgcGoogleCalendarResource_ACL * const aResource, bool aSendNotifications = True);
UnicodeString __fastcall ACL_Watch(const UnicodeString aCalendarId, TsgcGoogleCalendarWatch * const aWatch);
UnicodeString __fastcall CalendarList_Delete(const UnicodeString aCalendarId);
UnicodeString __fastcall CalendarList_Get(const UnicodeString aCalendarId);
UnicodeString __fastcall CalendarList_Insert(TsgcGoogleCalendarResource_CalendarList * const aResource, bool aColorRgbFormat = False);
UnicodeString __fastcall CalendarList_List(int aMaxResults = 250, UnicodeString aMinAccessRole = '', UnicodeString aPageToken = '', bool aShowDeleted = False, bool aShowHidden = False, UnicodeString aSyncToken = '');
UnicodeString __fastcall CalendarList_Patch(const UnicodeString aCalendarId, TsgcGoogleCalendarResource_CalendarList * const aResource, bool aColorRgbFormat = False);
UnicodeString __fastcall CalendarList_Update(const UnicodeString aCalendarId, TsgcGoogleCalendarResource_CalendarList * const aResource, bool aColorRgbFormat = False);
UnicodeString __fastcall CalendarList_Watch(TsgcGoogleCalendarWatch * const aWatch);
UnicodeString __fastcall Calendar_Clear(const UnicodeString aCalendarId);
UnicodeString __fastcall Calendar_Delete(const UnicodeString aCalendarId);
UnicodeString __fastcall Calendar_Get(const UnicodeString aCalendarId);
UnicodeString __fastcall Calendar_Insert(TsgcGoogleCalendarResource_Calendar * const aResource);
UnicodeString __fastcall Calendar_Patch(const UnicodeString aCalendarId, TsgcGoogleCalendarResource_Calendar * const aResource);
UnicodeString __fastcall Calendar_Update(const UnicodeString aCalendarId, TsgcGoogleCalendarResource_Calendar * const aResource);
UnicodeString __fastcall Channel_Stop(const UnicodeString aId, const UnicodeString aResourceId, const UnicodeString aToken = '');
UnicodeString __fastcall Color_Get();
UnicodeString __fastcall Event_Delete(const UnicodeString aCalendarId, const UnicodeString aEventId, bool aSendNotifications = False, const UnicodeString aSendUpdates = 'all');
UnicodeString __fastcall Event_Get(const UnicodeString aCalendarId, const UnicodeString aEventId, int aMaxAttendees = 0, const UnicodeString aTimeZone = '');
UnicodeString __fastcall Event_Import(const UnicodeString aCalendarId, const TsgcGoogleCalendarResource_Event aResource, int aConferenceDataVersion = 0, bool aSupportsAttachments = False);
UnicodeString __fastcall Event_Insert(const UnicodeString aCalendarId, const TsgcGoogleCalendarResource_Event aResource, int aConferenceDataVersion = 0, int aMaxAttendees = 0, const UnicodeString aSendUpdates = 'all', bool aSupportsAttachments = False);
UnicodeString __fastcall Event_Instances(const UnicodeString aCalendarId, const UnicodeString aEventId, int aMaxAttendees = 0, int aMaxResults = 250, const UnicodeString aOriginalStart = '', const UnicodeString aPageToken = '', bool aShowDeleted = False, System::TDateTime aTimeMax = 0, System::TDateTime aTimeMin = 0, const UnicodeString aTimeZone = '');
UnicodeString __fastcall Event_List(const UnicodeString aCalendarId, UnicodeString aICalUID = '', int aMaxAttendees = 0, int aMaxResults = 250, const UnicodeString aOrderBy = '', const UnicodeString aPageToken = '', const UnicodeString aPrivateExtendedProperty = '', const UnicodeString aQ = '', const UnicodeString aSharedExtendedProperty = '', bool aShowDeleted = False, bool aShowHiddenInvitations = False, bool aSingleEvents = False, UnicodeString aSyncToken = '', System::TDateTime aTimeMax = 0, System::TDateTime aTimeMin = 0, const UnicodeString aTimeZone = '', System::TDateTime aUpdatedMin = 0);
UnicodeString __fastcall Event_Move(const UnicodeString aCalendarId, const UnicodeString aEventId, const UnicodeString aDestination, const UnicodeString aSendUpdates = 'all');
UnicodeString __fastcall Event_Patch(const UnicodeString aCalendarId, const UnicodeString aEventId, const TsgcGoogleCalendarResource_Event aResource, int aConferenceDataVersion = 0, int aMaxAttendees = 0, const UnicodeString aSendUpdates = 'all', bool aSupportsAttachments = False);
UnicodeString __fastcall Event_QuickAdd(const UnicodeString aCalendarId, const UnicodeString aText, const UnicodeString aSendUpdates = 'all');
UnicodeString __fastcall Event_Update(const UnicodeString aCalendarId, const UnicodeString aEventId, const TsgcGoogleCalendarResource_Event aResource, int aConferenceDataVersion = 0, int aMaxAttendees = 0, const UnicodeString aSendUpdates = 'all', bool aSupportsAttachments = False);
UnicodeString __fastcall Event_Watch(const UnicodeString aCalendarId, TsgcGoogleCalendarWatch * const aWatch);
UnicodeString __fastcall Freebusy_Query(TStrings * const aItems, System::TDateTime aTimeMin, System::TDateTime aTimeMax, const UnicodeString aTimeZone = '', int aGroupExpansionMax = 0, int aCalendarExpansionMax = 0);
UnicodeString __fastcall Settings_Get(const UnicodeString aSetting);
UnicodeString __fastcall Settings_List(int aMaxResults = 0, const UnicodeString aPageToken = '', const UnicodeString aSyncToken = '');
UnicodeString __fastcall Settings_Watch(TsgcGoogleCalendarWatch * const aWatch);
void __fastcall LoadSettingsFromFile(const UnicodeString aFileName);
void __fastcall Clear();
bool __fastcall RefreshToken(const UnicodeString aToken);
```

