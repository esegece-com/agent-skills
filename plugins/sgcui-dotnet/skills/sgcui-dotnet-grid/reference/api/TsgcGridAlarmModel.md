# TsgcGridAlarmModel

namespace: esegece.sgcGrid
assembly: esegece.sgcGrid
host: none (model, shared by every host)
delphi: TsgcGridAlarmModel (unit sgcGrid_Alarm)

Add `using esegece.sgcGrid;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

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

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `TsgcGridAlarmPriorities FilterPriorities { get; set; }` | [TsgcGridAlarmPriorities](../types/TsgcGridAlarmPriorities.md) | The priorities that pass the filter, a set of 1 to 4. Empty (the default) passes every priority. |
| `TsgcGridAlarmStates FilterStates { get; set; }` | [TsgcGridAlarmStates](../types/TsgcGridAlarmStates.md) | The states that pass the filter. Empty (the default) passes every state. |
| `string FilterText { get; set; }` | `string` | Text searched in Tag and Message, not case sensitive. Empty passes every alarm. |
| `TsgcGridAlarm this[int Index] { get; }` | [TsgcGridAlarm](../types/TsgcGridAlarm.md) | |
| `bool KeepNormal { get; set; }` | `bool` | False (the default) removes an alarm when it reaches gasNormal. True keeps it in the list as a normal alarm. |
| `TsgcGridAlarmLog Log { get; }` | [TsgcGridAlarmLog](../types/TsgcGridAlarmLog.md) | The acknowledge log, see below. Public, read only. Registered edition only. |
| `TsgcUINotifyEvent OnChange { get; set; }` | [TsgcUINotifyEvent](../types/TsgcUINotifyEvent.md) | The list changed. Fires once per change, or once at the end of BeginUpdate and EndUpdate. |
| `TsgcGridAlarmGetTimeEvent OnGetTime { get; set; }` | [TsgcGridAlarmGetTimeEvent](../types/TsgcGridAlarmGetTimeEvent.md) | Replaces the clock of the model, for example with UTC or a test clock. |
| `TsgcGridAlarmLogEvent OnLog { get; set; }` | [TsgcGridAlarmLogEvent](../types/TsgcGridAlarmLogEvent.md) | A new entry was added to the acknowledge log, for example to write it to a database. Public. Registered edition only. |
| `TsgcGridAlarmSoundEvent OnSound { get; set; }` | [TsgcGridAlarmSoundEvent](../types/TsgcGridAlarmSoundEvent.md) | The highest priority of the unacknowledged active alarms changed. aPriority is the new one, 0 means silence. Play or stop the horn here. |
| `TsgcGridAlarmStateEvent OnStateChange { get; set; }` | [TsgcGridAlarmStateEvent](../types/TsgcGridAlarmStateEvent.md) | An alarm changed its state. It fires first, before the listeners, OnSound and OnChange. The handler may remove the alarm. |
| `string User { get; set; }` | `string` | The operator name stored by the commands that take no aUser parameter, and by the alarm menu. |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `bool Acknowledge(string aTag)` | `bool` | gasUnackActive becomes gasAckActive and gasUnackRTN becomes gasNormal. Stores AckBy (aUser, or User) and AckTime. Returns False when the alarm is not unacknowledged. |
| `bool Acknowledge(string aTag, string aUser)` | `bool` | gasUnackActive becomes gasAckActive and gasUnackRTN becomes gasNormal. Stores AckBy (aUser, or User) and AckTime. Returns False when the alarm is not unacknowledged. |
| `int AcknowledgeAll()` | `int` | Acknowledges every unacknowledged alarm that passes the filter, in one update, and returns how many were acknowledged. |
| `int AcknowledgeAll(string aUser)` | `int` | Acknowledges every unacknowledged alarm that passes the filter, in one update, and returns how many were acknowledged. |
| `void AddListener(TsgcGridAlarmListenerEvent aEvent)` | `void` | Register a TsgcGridAlarmListenerEvent that is told about every added, changed or removed alarm. TsgcGridAlarmLink uses it, an application normally uses the events below. |
| `void BeginUpdate()` | `void` | Group many changes: OnSound and OnChange fire once at the last EndUpdate. |
| `int CheckExpiry()` | `int` | Unshelves every shelved alarm whose ShelveExpiry has passed and returns how many. TsgcGridAlarmLink.Tick calls it; without a link the application calls it from a timer. |
| `bool ClearAlarm(string aTag)` | `bool` | The condition of aTag returned to normal: gasUnackActive becomes gasUnackRTN and gasAckActive becomes gasNormal. A shelved or suppressed alarm keeps its state and only records Active False. Returns False when the tag is unknown or nothing changed. |
| `int Count()` | `int` | The number of alarms, the alarm of a tag (nil when unknown) and its index (-1 when unknown). |
| `void EndUpdate()` | `void` | Group many changes: OnSound and OnChange fire once at the last EndUpdate. |
| `TsgcGridAlarm Find(string aTag)` | [TsgcGridAlarm](../types/TsgcGridAlarm.md) | The number of alarms, the alarm of a tag (nil when unknown) and its index (-1 when unknown). |
| `DateTime GetTime()` | `DateTime` | The clock of the model: OnGetTime when assigned, else Now. Virtual. |
| `int HighestUnackPriority()` | `int` | The highest priority (lowest number) of the alarms in gasUnackActive, 0 when there is none. |
| `int IndexOf(string aTag)` | `int` | The number of alarms, the alarm of a tag (nil when unknown) and its index (-1 when unknown). |
| `bool Matches(TsgcGridAlarm aAlarm)` | `bool` | True when the alarm passes FilterPriorities, FilterStates and FilterText. |
| `TsgcGridAlarm RaiseAlarm(string aTag, string aMessage, int aPriority)` | [TsgcGridAlarm](../types/TsgcGridAlarm.md) | Raises or updates the alarm of aTag and returns it. A new alarm, or one in gasNormal or gasUnackRTN, becomes gasUnackActive with a new Time (GetTime when aTime is not given). An alarm in any other state keeps it and only takes the new message and priority. Returns nil only when an OnStateChange handler removed the alarm. |
| `TsgcGridAlarm RaiseAlarm(string aTag, string aMessage, int aPriority, DateTime aTime)` | [TsgcGridAlarm](../types/TsgcGridAlarm.md) | Raises or updates the alarm of aTag and returns it. A new alarm, or one in gasNormal or gasUnackRTN, becomes gasUnackActive with a new Time (GetTime when aTime is not given). An alarm in any other state keeps it and only takes the new message and priority. Returns nil only when an OnStateChange handler removed the alarm. |
| `void RemoveAll()` | `void` | Removes every alarm without logging. |
| `void RemoveListener(TsgcGridAlarmListenerEvent aEvent)` | `void` | Register a TsgcGridAlarmListenerEvent that is told about every added, changed or removed alarm. TsgcGridAlarmLink uses it, an application normally uses the events below. |
| `string SaveToCSV(bool aFilteredOnly, char aDelimiter)` | `string` | The alarms as CSV, comma separated by default. |
| `void SaveToCSVFile(string aFileName, bool aFilteredOnly, char aDelimiter)` | `void` | The alarms as CSV, comma separated by default. |
| `string SaveToJSON(bool aFilteredOnly)` | `string` | The alarms as JSON. aFilteredOnly True writes only the alarms that pass the filter. |
| `void SaveToJSONFile(string aFileName, bool aFilteredOnly)` | `void` | The alarms as JSON. aFilteredOnly True writes only the alarms that pass the filter. |
| `bool Shelve(string aTag, int aSeconds)` | `bool` | Shelves the alarm for aSeconds: the state becomes gasShelved and ShelveExpiry is GetTime plus aSeconds. Shelving a shelved alarm again sets a new expiry. Returns False when aSeconds is not positive, the tag is unknown or the alarm is suppressed. |
| `bool Shelve(string aTag, int aSeconds, string aUser)` | `bool` | Shelves the alarm for aSeconds: the state becomes gasShelved and ShelveExpiry is GetTime plus aSeconds. Shelving a shelved alarm again sets a new expiry. Returns False when aSeconds is not positive, the tag is unknown or the alarm is suppressed. |
| `bool Suppress(string aTag)` | `bool` | Suppress puts any alarm that is not suppressed in gasSuppressed, with no expiry. Unsuppress brings it back like Unshelve. The alarm menu does not offer them, they are code only. |
| `bool Suppress(string aTag, string aUser)` | `bool` | Suppress puts any alarm that is not suppressed in gasSuppressed, with no expiry. Unsuppress brings it back like Unshelve. The alarm menu does not offer them, they are code only. |
| `int UnackCount()` | `int` | The number of alarms in gasUnackActive or gasUnackRTN, filter ignored. |
| `bool Unshelve(string aTag)` | `bool` | Brings a shelved alarm back: an active condition returns as a new gasUnackActive occurrence (new Time, AckBy cleared), an inactive one as gasNormal. Returns False when the alarm is not shelved. |
| `bool Unshelve(string aTag, string aUser)` | `bool` | Brings a shelved alarm back: an active condition returns as a new gasUnackActive occurrence (new Time, AckBy cleared), an inactive one as gasNormal. Returns False when the alarm is not shelved. |
| `bool Unsuppress(string aTag)` | `bool` | Suppress puts any alarm that is not suppressed in gasSuppressed, with no expiry. Unsuppress brings it back like Unshelve. The alarm menu does not offer them, they are code only. |
| `bool Unsuppress(string aTag, string aUser)` | `bool` | Suppress puts any alarm that is not suppressed in gasSuppressed, with no expiry. Unsuppress brings it back like Unshelve. The alarm menu does not offer them, they are code only. |

