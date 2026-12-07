# TsgcPlannerICalendar

unit: sgcPlanner_ICal

Add `sgcPlanner_ICal` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcPlanner_ICal

**TsgcPlannerICalendar** imports and exports the VEVENTs of iCalendar files (RFC 5545), the format of Google Calendar, Outlook and Apple Calendar, into and from a TsgcPlannerData. It is part of the Registered edition (SGC_PLANNER_ADVANCED).

- The Id of an item is the UID of its event. An event with a RECURRENCE-ID becomes a modified occurrence of its series.
- Times in UTC (Z) and with a TZID are converted to the local wall clock, with the VTIMEZONE of the file. A DTSTART TZID without a VTIMEZONE that the time zone resolver understands (an IANA name or a fixed offset) becomes the TimeZone of the item, and its times are read as the wall clock of that zone. Any other unknown TZID gives one warning and is read as local time. On export, an item TimeZone that resolves is written as a TZID, without a VTIMEZONE. See Time Zones.
- The first DISPLAY VALARM whose TRIGGER is a duration before (or at) the start is the ReminderMinutes of the item. An item with ReminderMinutes of 0 or more is exported with a DISPLAY VALARM and `TRIGGER:-PT<n>M`. See Reminders.
- STATUS maps to the Status of the item, RESOURCES to its resources (missing resources are created), RELATED-TO with RELTYPE=PARENT to ParentId, and RRULE and EXDATE to the recurrence. The other item fields travel in X-SGC properties, so an export followed by an import gives the same data. Dependencies are not exported.
- A text without BEGIN:VCALENDAR raises EsgcPlannerError and leaves the data unchanged. An import is one update, so the views get one notification.

### Example: Merging a calendar and writing it back

```pascal
uses
  SysUtils, Classes,
  sgcPlanner_Data, sgcPlanner_ICal;

type
  TICalLog = class
  public
    Lines: TStrings;
    procedure ImportWarning(Sender: TObject; aLine: Integer;
      const aMessage: string);
  end;

procedure TICalLog.ImportWarning(Sender: TObject; aLine: Integer;
  const aMessage: string);
begin
  Lines.Add(Format('line %d: %s', [aLine, aMessage]));
end;

procedure SyncCalendar(aData: TsgcPlannerData; aLog: TICalLog;
  const aFileName: string);
var
  oICal: TsgcPlannerICalendar;
begin
  oICal := TsgcPlannerICalendar.Create(nil);
  try
    oICal.Data := aData;
    // update the events with the same UID, add the new ones
    oICal.ImportMode := pimMerge;
    oICal.OnImportWarning := aLog.ImportWarning;
    oICal.ImportFromFile(aFileName);
    // and write the whole data back as one calendar
    oICal.ExportUTC := True;
    oICal.ExportToFile(ChangeFileExt(aFileName, '.out.ics'));
  finally
    oICal.Free;
  end;
end;
```

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `WarningCount: Integer (read-only)` | `Integer` | `__property int WarningCount /* read-only */;` | Public, read only. The warnings of the last import. |
| `Data: TsgcPlannerData` | [TsgcPlannerData](../types/TsgcPlannerData.md) | `__property TsgcPlannerData * Data;` | The data to import into or export from. |
| `ExportUTC: Boolean` | `Boolean` | `__property bool ExportUTC;` | Writes the times of the events that do not repeat in UTC. Series and modified occurrences are always written as floating local times, which stay right across daylight saving changes. Default True. |
| `ImportMode: TsgcPlannerICalImportMode` | [TsgcPlannerICalImportMode](../types/TsgcPlannerICalImportMode.md) | `__property TsgcPlannerICalImportMode ImportMode;` | pimReplace (default) deletes the items and dependencies first and keeps the resources, statuses, calendar and ProjectStart. pimMerge updates the items with the same Id and adds the others. |
| `ProductId: string` | `string` | `__property UnicodeString ProductId;` | The PRODID of the exported calendar. Default `-//eSeGeCe//sgcPlanner//EN`. |

## Events

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `OnImportWarning: TsgcPlannerICalWarningEvent` | [TsgcPlannerICalWarningEvent](../types/TsgcPlannerICalWarningEvent.md) | `__property TsgcPlannerICalWarningEvent OnImportWarning;` | A part of the file that was skipped or read approximately: aLine and aMessage, for example an RRULE outside the supported subset, an RDATE or an unknown time zone. |

## Methods

Delphi

```pascal
procedure ImportFromString(const aText: string);
procedure ImportFromStream(aStream: TStream);
procedure ImportFromFile(const aFileName: string);
function ExportToString: string;
procedure ExportToStream(aStream: TStream);
procedure ExportToFile(const aFileName: string);
```

C++Builder

```cpp
void __fastcall ImportFromString(const UnicodeString aText);
void __fastcall ImportFromStream(TStream * aStream);
void __fastcall ImportFromFile(const UnicodeString aFileName);
UnicodeString __fastcall ExportToString();
void __fastcall ExportToStream(TStream * aStream);
void __fastcall ExportToFile(const UnicodeString aFileName);
```

| Methods | Description |
| --- | --- |
| `ImportFromString` | Reads a calendar. Files and streams are UTF-8, with or without BOM. Invalid UTF-8 is read as Latin-1, with a warning. |
| `ImportFromStream` | Reads a calendar. Files and streams are UTF-8, with or without BOM. Invalid UTF-8 is read as Latin-1, with a warning. |
| `ImportFromFile` | Reads a calendar. Files and streams are UTF-8, with or without BOM. Invalid UTF-8 is read as Latin-1, with a warning. |
| `ExportToString` | The data as iCalendar text. |
| `ExportToStream` | Writes the data as one calendar, in UTF-8. |
| `ExportToFile` | Writes the data as one calendar, in UTF-8. |

## Method details

### ImportFromString

Reads a calendar. Files and streams are UTF-8, with or without BOM. Invalid UTF-8 is read as Latin-1, with a warning.

```pascal
procedure ImportFromString(const aText: string);
```

```cpp
void __fastcall ImportFromString(const UnicodeString aText);
```

### ImportFromStream

Reads a calendar. Files and streams are UTF-8, with or without BOM. Invalid UTF-8 is read as Latin-1, with a warning.

```pascal
procedure ImportFromStream(aStream: TStream);
```

```cpp
void __fastcall ImportFromStream(TStream * aStream);
```

### ImportFromFile

Reads a calendar. Files and streams are UTF-8, with or without BOM. Invalid UTF-8 is read as Latin-1, with a warning.

```pascal
procedure ImportFromFile(const aFileName: string);
```

```cpp
void __fastcall ImportFromFile(const UnicodeString aFileName);
```

### ExportToString

The data as iCalendar text.

```pascal
function ExportToString: string;
```

```cpp
UnicodeString __fastcall ExportToString();
```

**Returns:** string

### ExportToStream

Writes the data as one calendar, in UTF-8.

```pascal
procedure ExportToStream(aStream: TStream);
```

```cpp
void __fastcall ExportToStream(TStream * aStream);
```

### ExportToFile

Writes the data as one calendar, in UTF-8.

```pascal
procedure ExportToFile(const aFileName: string);
```

```cpp
void __fastcall ExportToFile(const UnicodeString aFileName);
```

