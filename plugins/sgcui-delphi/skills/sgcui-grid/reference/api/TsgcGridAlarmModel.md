# TsgcGridAlarmModel

unit: sgcGrid_Alarm

Add `sgcGrid_Alarm` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

**Classes:** TsgcGridAlarmModel, TsgcGridAlarm, TsgcGridAlarmLog and TsgcGridAlarmLogEntry (unit sgcGrid_Alarm). In .NET: TsgcGridAlarmModel, TsgcGridAlarm, TsgcGridAlarmLog and TsgcGridAlarmLogEntry in the namespace esegece.sgcGrid, see .NET Alarm List.

A non-visual component that keeps an ISA-18.2 alarm list. The application raises and clears the alarms, the model keeps their state, takes the operator commands (Acknowledge, Acknowledge All, Shelve, Unshelve, Suppress, Unsuppress), filters the list and exports it as JSON or CSV. The model never evaluates limits on tags: deciding that a pressure is too high is the job of the application. It is on the SGC Grid page of the component palette, and a TsgcGridAlarmLink shows it in a grid.

The model is in every edition, Community included. The acknowledge log (Log, OnLog, TsgcGridAlarmLog and TsgcGridAlarmLogEntry) is part of the Registered edition only, see Editions.

The model is used from the main thread only. A worker thread that reads a process value queues its RaiseAlarm and ClearAlarm calls with TThread.Queue.

### States

Each alarm is identified by its Tag and has one state of TsgcGridAlarmState. The identifier is the text written by the JSON and CSV export, it is never translated.

| State | Identifier | Meaning |
| --- | --- | --- |
| gasUnackActive | unackActive | The condition is active and the operator has not acknowledged it. |
| gasAckActive | ackActive | The condition is active and acknowledged. |
| gasUnackRTN | unackRtn | The condition returned to normal before the operator acknowledged it. |
| gasNormal | normal | Nothing to show. A normal alarm leaves the list unless KeepNormal is True. |
| gasShelved | shelved | Taken out of the operator's attention until ShelveExpiry or Unshelve. |
| gasSuppressed | suppressed | Taken out of the operator's attention until Unsuppress, with no expiry. |

Priorities go from 1, the highest, to 4. RaiseAlarm clamps any other value to that range. The transitions are described in Alarm List.

### TsgcGridAlarm

One alarm, owned by the model and read only for the application.

| Property | Type | Description |
| --- | --- | --- |
| Tag | string | The key of the alarm, such as PT-101. One alarm per tag. |
| Message | string | The text of the last RaiseAlarm. |
| Priority | Integer | 1 to 4, 1 is the highest. |
| State | TsgcGridAlarmState | The ISA-18.2 state. |
| Active | Boolean | The process condition as last raised or cleared. A shelved or suppressed alarm keeps tracking it. |
| IsUnacknowledged | Boolean | True in gasUnackActive and gasUnackRTN. |
| Time | TDateTime | The activation time of the current occurrence. |
| AckBy, AckTime | string, TDateTime | Who acknowledged the current occurrence and when. Empty and 0 when it is not acknowledged. |
| ShelveExpiry | TDateTime | When a shelved alarm comes back. 0 when it is not shelved. |

### Acknowledge log

In the Registered edition every Acknowledge, Shelve, Unshelve, Suppress and Unsuppress, and every shelve that expires, adds a TsgcGridAlarmLogEntry to Log, oldest first. Raising and clearing alarms is not logged. The log lives in memory: MaxCount (10000 by default) drops the oldest entries, and the application saves it with SaveToJSON, SaveToJSONFile, SaveToCSV or SaveToCSVFile, or with OnLog. Clear empties it.

| Entry property | Description |
| --- | --- |
| Time, User | When and by whom. User is empty for an expired shelve. |
| Action | gaaAcknowledge, gaaShelve, gaaUnshelve, gaaShelveExpired, gaaSuppress or gaaUnsuppress. sgcGridAlarmActionId returns acknowledge, shelve, unshelve, shelveExpired, suppress or unsuppress. |
| Tag, Message, Priority | The alarm at the time of the command. |
| OldState, NewState | The state before and after the command. |
| ShelveExpiry | The expiry set by a shelve, 0 otherwise. |

### Example

A model created by code, an alarm raised from a value and acknowledged by the operator:

```pascal
uses
  SysUtils, Classes, Forms,
  sgcGrid_Alarm;

procedure Demo(aForm: TForm);
var
  oModel: TsgcGridAlarmModel;
begin
  oModel := TsgcGridAlarmModel.Create(aForm);
  oModel.User := 'operator1';
  oModel.RaiseAlarm('PT-101', 'Pressure high', 2);
  // gasUnackActive, then gasAckActive
  oModel.Acknowledge('PT-101');
  // gasAckActive becomes gasNormal and the alarm leaves the list
  oModel.ClearAlarm('PT-101');
end;
```

```cpp
#include <vcl.h>
#include "sgcGrid_Alarm.hpp"

void Demo(TForm *aForm)
{
  TsgcGridAlarmModel *oModel = new TsgcGridAlarmModel(aForm);
  oModel->User = "operator1";
  oModel->RaiseAlarm("PT-101", "Pressure high", 2);
  // gasUnackActive, then gasAckActive
  oModel->Acknowledge("PT-101");
  // gasAckActive becomes gasNormal and the alarm leaves the list
  oModel->ClearAlarm("PT-101");
}
```

A complete example with the grid, the menu and the export is in Alarm List.

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `Alarms[Index: Integer]: TsgcGridAlarm (read-only)` | [TsgcGridAlarm](../types/TsgcGridAlarm.md) | `__property TsgcGridAlarm * Alarms[Index: Integer] /* read-only */;` | The alarms in the order they were first raised, indexed from 0. Default property, public, read only. The filter does not hide alarms here. |
| `Log: TsgcGridAlarmLog (read-only)` | [TsgcGridAlarmLog](../types/TsgcGridAlarmLog.md) | `__property TsgcGridAlarmLog * Log /* read-only */;` | The acknowledge log, see below. Public, read only. Registered edition only. |
| `FilterPriorities: TsgcGridAlarmPriorities` | `TsgcGridAlarmPriorities` | `__property TsgcGridAlarmPriorities FilterPriorities;` | The priorities that pass the filter, a set of 1 to 4. Empty (the default) passes every priority. |
| `FilterStates: TsgcGridAlarmStates` | `TsgcGridAlarmStates` | `__property TsgcGridAlarmStates FilterStates;` | The states that pass the filter. Empty (the default) passes every state. |
| `FilterText: string` | `string` | `__property UnicodeString FilterText;` | Text searched in Tag and Message, not case sensitive. Empty passes every alarm. |
| `KeepNormal: Boolean` | `Boolean` | `__property bool KeepNormal;` | False (the default) removes an alarm when it reaches gasNormal. True keeps it in the list as a normal alarm. |
| `User: string` | `string` | `__property UnicodeString User;` | The operator name stored by the commands that take no aUser parameter, and by the alarm menu. |

## Events

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `OnLog: TsgcGridAlarmLogEvent` | [TsgcGridAlarmLogEvent](../types/TsgcGridAlarmLogEvent.md) | `__property TsgcGridAlarmLogEvent OnLog;` | A new entry was added to the acknowledge log, for example to write it to a database. Public. Registered edition only. |
| `OnChange: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnChange;` | The list changed. Fires once per change, or once at the end of BeginUpdate and EndUpdate. |
| `OnGetTime: TsgcGridAlarmGetTimeEvent` | [TsgcGridAlarmGetTimeEvent](../types/TsgcGridAlarmGetTimeEvent.md) | `__property TsgcGridAlarmGetTimeEvent OnGetTime;` | Replaces the clock of the model, for example with UTC or a test clock. |
| `OnSound: TsgcGridAlarmSoundEvent` | [TsgcGridAlarmSoundEvent](../types/TsgcGridAlarmSoundEvent.md) | `__property TsgcGridAlarmSoundEvent OnSound;` | The highest priority of the unacknowledged active alarms changed. aPriority is the new one, 0 means silence. Play or stop the horn here. |
| `OnStateChange: TsgcGridAlarmStateEvent` | [TsgcGridAlarmStateEvent](../types/TsgcGridAlarmStateEvent.md) | `__property TsgcGridAlarmStateEvent OnStateChange;` | An alarm changed its state. It fires first, before the listeners, OnSound and OnChange. The handler may remove the alarm. |

## Methods

Delphi

```pascal
function RaiseAlarm(const aTag, aMessage: string; aPriority: Integer): TsgcGridAlarm;
function RaiseAlarm(const aTag, aMessage: string; aPriority: Integer; aTime: TDateTime): TsgcGridAlarm;
function ClearAlarm(const aTag: string): Boolean;
function Acknowledge(const aTag: string): Boolean;
function Acknowledge(const aTag, aUser: string): Boolean;
function AcknowledgeAll: Integer;
function AcknowledgeAll(const aUser: string): Integer;
function Shelve(const aTag: string; aSeconds: Integer): Boolean;
function Shelve(const aTag: string; aSeconds: Integer; const aUser: string): Boolean;
function Unshelve(const aTag: string): Boolean;
function Unshelve(const aTag, aUser: string): Boolean;
function Suppress(const aTag: string): Boolean;
function Suppress(const aTag, aUser: string): Boolean;
function Unsuppress(const aTag: string): Boolean;
function Unsuppress(const aTag, aUser: string): Boolean;
function CheckExpiry: Integer;
procedure RemoveAll;
procedure BeginUpdate;
procedure EndUpdate;
function Count: Integer;
function Find(const aTag: string): TsgcGridAlarm;
function IndexOf(const aTag: string): Integer;
function Matches(aAlarm: TsgcGridAlarm): Boolean;
function UnackCount: Integer;
function HighestUnackPriority: Integer;
function GetTime: TDateTime;
procedure AddListener(aEvent: TsgcGridAlarmListenerEvent);
procedure RemoveListener(aEvent: TsgcGridAlarmListenerEvent);
function SaveToJSON(aFilteredOnly: Boolean = False): string;
procedure SaveToJSONFile(const aFileName: string; aFilteredOnly: Boolean = False);
function SaveToCSV(aFilteredOnly: Boolean = False; aDelimiter: Char = ','): string;
procedure SaveToCSVFile(const aFileName: string; aFilteredOnly: Boolean = False; aDelimiter: Char = ',');
```

C++Builder

```cpp
TsgcGridAlarm * __fastcall RaiseAlarm(const UnicodeString aTag, const UnicodeString aMessage, int aPriority);
TsgcGridAlarm * __fastcall RaiseAlarm(const UnicodeString aTag, const UnicodeString aMessage, int aPriority, System::TDateTime aTime);
bool __fastcall ClearAlarm(const UnicodeString aTag);
bool __fastcall Acknowledge(const UnicodeString aTag);
bool __fastcall Acknowledge(const UnicodeString aTag, const UnicodeString aUser);
int __fastcall AcknowledgeAll();
int __fastcall AcknowledgeAll(const UnicodeString aUser);
bool __fastcall Shelve(const UnicodeString aTag, int aSeconds);
bool __fastcall Shelve(const UnicodeString aTag, int aSeconds, const UnicodeString aUser);
bool __fastcall Unshelve(const UnicodeString aTag);
bool __fastcall Unshelve(const UnicodeString aTag, const UnicodeString aUser);
bool __fastcall Suppress(const UnicodeString aTag);
bool __fastcall Suppress(const UnicodeString aTag, const UnicodeString aUser);
bool __fastcall Unsuppress(const UnicodeString aTag);
bool __fastcall Unsuppress(const UnicodeString aTag, const UnicodeString aUser);
int __fastcall CheckExpiry();
void __fastcall RemoveAll();
void __fastcall BeginUpdate();
void __fastcall EndUpdate();
int __fastcall Count();
TsgcGridAlarm * __fastcall Find(const UnicodeString aTag);
int __fastcall IndexOf(const UnicodeString aTag);
bool __fastcall Matches(TsgcGridAlarm * aAlarm);
int __fastcall UnackCount();
int __fastcall HighestUnackPriority();
System::TDateTime __fastcall GetTime();
void __fastcall AddListener(TsgcGridAlarmListenerEvent aEvent);
void __fastcall RemoveListener(TsgcGridAlarmListenerEvent aEvent);
UnicodeString __fastcall SaveToJSON(bool aFilteredOnly = False);
void __fastcall SaveToJSONFile(const UnicodeString aFileName, bool aFilteredOnly = False);
UnicodeString __fastcall SaveToCSV(bool aFilteredOnly = False, wchar_t aDelimiter = ',');
void __fastcall SaveToCSVFile(const UnicodeString aFileName, bool aFilteredOnly = False, wchar_t aDelimiter = ',');
```

| Methods | Description |
| --- | --- |
| `RaiseAlarm` | Raises or updates the alarm of aTag and returns it. A new alarm, or one in gasNormal or gasUnackRTN, becomes gasUnackActive with a new Time (GetTime when aTime is not given). An alarm in any other state keeps it and only takes the new message and priority. Returns nil only when an OnStateChange handler removed the alarm. |
| `ClearAlarm` | The condition of aTag returned to normal: gasUnackActive becomes gasUnackRTN and gasAckActive becomes gasNormal. A shelved or suppressed alarm keeps its state and only records Active False. Returns False when the tag is unknown or nothing changed. |
| `Acknowledge` | gasUnackActive becomes gasAckActive and gasUnackRTN becomes gasNormal. Stores AckBy (aUser, or User) and AckTime. Returns False when the alarm is not unacknowledged. |
| `AcknowledgeAll` | Acknowledges every unacknowledged alarm that passes the filter, in one update, and returns how many were acknowledged. |
| `Shelve` | Shelves the alarm for aSeconds: the state becomes gasShelved and ShelveExpiry is GetTime plus aSeconds. Shelving a shelved alarm again sets a new expiry. Returns False when aSeconds is not positive, the tag is unknown or the alarm is suppressed. |
| `Unshelve` | Brings a shelved alarm back: an active condition returns as a new gasUnackActive occurrence (new Time, AckBy cleared), an inactive one as gasNormal. Returns False when the alarm is not shelved. |
| `Suppress` | Suppress puts any alarm that is not suppressed in gasSuppressed, with no expiry. Unsuppress brings it back like Unshelve. The alarm menu does not offer them, they are code only. |
| `Unsuppress` | Suppress puts any alarm that is not suppressed in gasSuppressed, with no expiry. Unsuppress brings it back like Unshelve. The alarm menu does not offer them, they are code only. |
| `CheckExpiry` | Unshelves every shelved alarm whose ShelveExpiry has passed and returns how many. TsgcGridAlarmLink.Tick calls it; without a link the application calls it from a timer. |
| `RemoveAll` | Removes every alarm without logging. |
| `BeginUpdate` | Group many changes: OnSound and OnChange fire once at the last EndUpdate. |
| `EndUpdate` | Group many changes: OnSound and OnChange fire once at the last EndUpdate. |
| `Count` | The number of alarms, the alarm of a tag (nil when unknown) and its index (-1 when unknown). |
| `Find` | The number of alarms, the alarm of a tag (nil when unknown) and its index (-1 when unknown). |
| `IndexOf` | The number of alarms, the alarm of a tag (nil when unknown) and its index (-1 when unknown). |
| `Matches` | True when the alarm passes FilterPriorities, FilterStates and FilterText. |
| `UnackCount` | The number of alarms in gasUnackActive or gasUnackRTN, filter ignored. |
| `HighestUnackPriority` | The highest priority (lowest number) of the alarms in gasUnackActive, 0 when there is none. |
| `GetTime` | The clock of the model: OnGetTime when assigned, else Now. Virtual. |
| `AddListener` | Register a TsgcGridAlarmListenerEvent that is told about every added, changed or removed alarm. TsgcGridAlarmLink uses it, an application normally uses the events below. |
| `RemoveListener` | Register a TsgcGridAlarmListenerEvent that is told about every added, changed or removed alarm. TsgcGridAlarmLink uses it, an application normally uses the events below. |
| `SaveToJSON` | The alarms as JSON. aFilteredOnly True writes only the alarms that pass the filter. |
| `SaveToJSONFile` | The alarms as JSON. aFilteredOnly True writes only the alarms that pass the filter. |
| `SaveToCSV` | The alarms as CSV, comma separated by default. |
| `SaveToCSVFile` | The alarms as CSV, comma separated by default. |

## Method details

### RaiseAlarm

Raises or updates the alarm of aTag and returns it. A new alarm, or one in gasNormal or gasUnackRTN, becomes gasUnackActive with a new Time (GetTime when aTime is not given). An alarm in any other state keeps it and only takes the new message and priority. Returns nil only when an OnStateChange handler removed the alarm.

```pascal
function RaiseAlarm(const aTag, aMessage: string; aPriority: Integer): TsgcGridAlarm;
function RaiseAlarm(const aTag, aMessage: string; aPriority: Integer; aTime: TDateTime): TsgcGridAlarm;
```

```cpp
TsgcGridAlarm * __fastcall RaiseAlarm(const UnicodeString aTag, const UnicodeString aMessage, int aPriority);
TsgcGridAlarm * __fastcall RaiseAlarm(const UnicodeString aTag, const UnicodeString aMessage, int aPriority, System::TDateTime aTime);
```

### ClearAlarm

The condition of aTag returned to normal: gasUnackActive becomes gasUnackRTN and gasAckActive becomes gasNormal. A shelved or suppressed alarm keeps its state and only records Active False. Returns False when the tag is unknown or nothing changed.

```pascal
function ClearAlarm(const aTag: string): Boolean;
```

```cpp
bool __fastcall ClearAlarm(const UnicodeString aTag);
```

### Acknowledge

gasUnackActive becomes gasAckActive and gasUnackRTN becomes gasNormal. Stores AckBy (aUser, or User) and AckTime. Returns False when the alarm is not unacknowledged.

```pascal
function Acknowledge(const aTag: string): Boolean;
function Acknowledge(const aTag, aUser: string): Boolean;
```

```cpp
bool __fastcall Acknowledge(const UnicodeString aTag);
bool __fastcall Acknowledge(const UnicodeString aTag, const UnicodeString aUser);
```

### AcknowledgeAll

Acknowledges every unacknowledged alarm that passes the filter, in one update, and returns how many were acknowledged.

```pascal
function AcknowledgeAll: Integer;
function AcknowledgeAll(const aUser: string): Integer;
```

```cpp
int __fastcall AcknowledgeAll();
int __fastcall AcknowledgeAll(const UnicodeString aUser);
```

### Shelve

Shelves the alarm for aSeconds: the state becomes gasShelved and ShelveExpiry is GetTime plus aSeconds. Shelving a shelved alarm again sets a new expiry. Returns False when aSeconds is not positive, the tag is unknown or the alarm is suppressed.

```pascal
function Shelve(const aTag: string; aSeconds: Integer): Boolean;
function Shelve(const aTag: string; aSeconds: Integer; const aUser: string): Boolean;
```

```cpp
bool __fastcall Shelve(const UnicodeString aTag, int aSeconds);
bool __fastcall Shelve(const UnicodeString aTag, int aSeconds, const UnicodeString aUser);
```

### Unshelve

Brings a shelved alarm back: an active condition returns as a new gasUnackActive occurrence (new Time, AckBy cleared), an inactive one as gasNormal. Returns False when the alarm is not shelved.

```pascal
function Unshelve(const aTag: string): Boolean;
function Unshelve(const aTag, aUser: string): Boolean;
```

```cpp
bool __fastcall Unshelve(const UnicodeString aTag);
bool __fastcall Unshelve(const UnicodeString aTag, const UnicodeString aUser);
```

### Suppress

Suppress puts any alarm that is not suppressed in gasSuppressed, with no expiry. Unsuppress brings it back like Unshelve. The alarm menu does not offer them, they are code only.

```pascal
function Suppress(const aTag: string): Boolean;
function Suppress(const aTag, aUser: string): Boolean;
```

```cpp
bool __fastcall Suppress(const UnicodeString aTag);
bool __fastcall Suppress(const UnicodeString aTag, const UnicodeString aUser);
```

### Unsuppress

Suppress puts any alarm that is not suppressed in gasSuppressed, with no expiry. Unsuppress brings it back like Unshelve. The alarm menu does not offer them, they are code only.

```pascal
function Unsuppress(const aTag: string): Boolean;
function Unsuppress(const aTag, aUser: string): Boolean;
```

```cpp
bool __fastcall Unsuppress(const UnicodeString aTag);
bool __fastcall Unsuppress(const UnicodeString aTag, const UnicodeString aUser);
```

### CheckExpiry

Unshelves every shelved alarm whose ShelveExpiry has passed and returns how many. TsgcGridAlarmLink.Tick calls it; without a link the application calls it from a timer.

```pascal
function CheckExpiry: Integer;
```

```cpp
int __fastcall CheckExpiry();
```

### RemoveAll

Removes every alarm without logging.

```pascal
procedure RemoveAll;
```

```cpp
void __fastcall RemoveAll();
```

### BeginUpdate

Group many changes: OnSound and OnChange fire once at the last EndUpdate.

```pascal
procedure BeginUpdate;
```

```cpp
void __fastcall BeginUpdate();
```

### EndUpdate

Group many changes: OnSound and OnChange fire once at the last EndUpdate.

```pascal
procedure EndUpdate;
```

```cpp
void __fastcall EndUpdate();
```

### Count

The number of alarms, the alarm of a tag (nil when unknown) and its index (-1 when unknown).

```pascal
function Count: Integer;
```

```cpp
int __fastcall Count();
```

### Find

The number of alarms, the alarm of a tag (nil when unknown) and its index (-1 when unknown).

```pascal
function Find(const aTag: string): TsgcGridAlarm;
```

```cpp
TsgcGridAlarm * __fastcall Find(const UnicodeString aTag);
```

### IndexOf

The number of alarms, the alarm of a tag (nil when unknown) and its index (-1 when unknown).

```pascal
function IndexOf(const aTag: string): Integer;
```

```cpp
int __fastcall IndexOf(const UnicodeString aTag);
```

### Matches

True when the alarm passes FilterPriorities, FilterStates and FilterText.

```pascal
function Matches(aAlarm: TsgcGridAlarm): Boolean;
```

```cpp
bool __fastcall Matches(TsgcGridAlarm * aAlarm);
```

### UnackCount

The number of alarms in gasUnackActive or gasUnackRTN, filter ignored.

```pascal
function UnackCount: Integer;
```

```cpp
int __fastcall UnackCount();
```

### HighestUnackPriority

The highest priority (lowest number) of the alarms in gasUnackActive, 0 when there is none.

```pascal
function HighestUnackPriority: Integer;
```

```cpp
int __fastcall HighestUnackPriority();
```

### GetTime

The clock of the model: OnGetTime when assigned, else Now. Virtual.

```pascal
function GetTime: TDateTime;
```

```cpp
System::TDateTime __fastcall GetTime();
```

### AddListener

Register a TsgcGridAlarmListenerEvent that is told about every added, changed or removed alarm. TsgcGridAlarmLink uses it, an application normally uses the events below.

```pascal
procedure AddListener(aEvent: TsgcGridAlarmListenerEvent);
```

```cpp
void __fastcall AddListener(TsgcGridAlarmListenerEvent aEvent);
```

### RemoveListener

Register a TsgcGridAlarmListenerEvent that is told about every added, changed or removed alarm. TsgcGridAlarmLink uses it, an application normally uses the events below.

```pascal
procedure RemoveListener(aEvent: TsgcGridAlarmListenerEvent);
```

```cpp
void __fastcall RemoveListener(TsgcGridAlarmListenerEvent aEvent);
```

### SaveToJSON

The alarms as JSON. aFilteredOnly True writes only the alarms that pass the filter.

```pascal
function SaveToJSON(aFilteredOnly: Boolean = False): string;
```

```cpp
UnicodeString __fastcall SaveToJSON(bool aFilteredOnly = False);
```

### SaveToJSONFile

The alarms as JSON. aFilteredOnly True writes only the alarms that pass the filter.

```pascal
procedure SaveToJSONFile(const aFileName: string; aFilteredOnly: Boolean = False);
```

```cpp
void __fastcall SaveToJSONFile(const UnicodeString aFileName, bool aFilteredOnly = False);
```

### SaveToCSV

The alarms as CSV, comma separated by default.

```pascal
function SaveToCSV(aFilteredOnly: Boolean = False; aDelimiter: Char = ','): string;
```

```cpp
UnicodeString __fastcall SaveToCSV(bool aFilteredOnly = False, wchar_t aDelimiter = ',');
```

### SaveToCSVFile

The alarms as CSV, comma separated by default.

```pascal
procedure SaveToCSVFile(const aFileName: string; aFilteredOnly: Boolean = False; aDelimiter: Char = ',');
```

```cpp
void __fastcall SaveToCSVFile(const UnicodeString aFileName, bool aFilteredOnly = False, wchar_t aDelimiter = ',');
```

