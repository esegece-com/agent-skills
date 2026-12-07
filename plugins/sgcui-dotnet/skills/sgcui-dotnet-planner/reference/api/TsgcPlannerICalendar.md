# TsgcPlannerICalendar

namespace: esegece.sgcPlanner
assembly: esegece.sgcPlanner
host: none (model, shared by every host)
delphi: TsgcPlannerICalendar (unit sgcPlanner_ICal)

Add `using esegece.sgcPlanner;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcPlanner_ICal

**TsgcPlannerICalendar** imports and exports the VEVENTs of iCalendar files (RFC 5545), the format of Google Calendar, Outlook and Apple Calendar, into and from a TsgcPlannerData. It is part of the Registered edition (SGC_PLANNER_ADVANCED).

- The Id of an item is the UID of its event. An event with a RECURRENCE-ID becomes a modified occurrence of its series.
- Times in UTC (Z) and with a TZID are converted to the local wall clock, with the VTIMEZONE of the file. A DTSTART TZID without a VTIMEZONE that the time zone resolver understands (an IANA name or a fixed offset) becomes the TimeZone of the item, and its times are read as the wall clock of that zone. Any other unknown TZID gives one warning and is read as local time. On export, an item TimeZone that resolves is written as a TZID, without a VTIMEZONE. See Time Zones.
- The first DISPLAY VALARM whose TRIGGER is a duration before (or at) the start is the ReminderMinutes of the item. An item with ReminderMinutes of 0 or more is exported with a DISPLAY VALARM and `TRIGGER:-PT<n>M`. See Reminders.
- STATUS maps to the Status of the item, RESOURCES to its resources (missing resources are created), RELATED-TO with RELTYPE=PARENT to ParentId, and RRULE and EXDATE to the recurrence. The other item fields travel in X-SGC properties, so an export followed by an import gives the same data. Dependencies are not exported.
- A text without BEGIN:VCALENDAR raises EsgcPlannerError and leaves the data unchanged. An import is one update, so the views get one notification.

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `TsgcPlannerData Data { get; set; }` | `TsgcPlannerData` | The data to import into or export from. |
| `bool ExportUTC { get; set; }` | `bool` | Writes the times of the events that do not repeat in UTC. Series and modified occurrences are always written as floating local times, which stay right across daylight saving changes. Default True. |
| `TsgcPlannerICalImportMode ImportMode { get; set; }` | [TsgcPlannerICalImportMode](../types/TsgcPlannerICalImportMode.md) | pimReplace (default) deletes the items and dependencies first and keeps the resources, statuses, calendar and ProjectStart. pimMerge updates the items with the same Id and adds the others. |
| `TsgcPlannerICalWarningEvent OnImportWarning { get; set; }` | [TsgcPlannerICalWarningEvent](../types/TsgcPlannerICalWarningEvent.md) | A part of the file that was skipped or read approximately: aLine and aMessage, for example an RRULE outside the supported subset, an RDATE or an unknown time zone. |
| `object Owner { get; }` | `object` | |
| `string ProductId { get; set; }` | `string` | The PRODID of the exported calendar. Default `-//eSeGeCe//sgcPlanner//EN`. |
| `int WarningCount { get; }` | `int` | Public, read only. The warnings of the last import. |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `void ExportToFile(string aFileName)` | `void` | Writes the data as one calendar, in UTF-8. |
| `void ExportToStream(Stream aStream)` | `void` | Writes the data as one calendar, in UTF-8. |
| `string ExportToString()` | `string` | The data as iCalendar text. |
| `void ImportFromFile(string aFileName)` | `void` | Reads a calendar. Files and streams are UTF-8, with or without BOM. Invalid UTF-8 is read as Latin-1, with a warning. |
| `void ImportFromStream(Stream aStream)` | `void` | Reads a calendar. Files and streams are UTF-8, with or without BOM. Invalid UTF-8 is read as Latin-1, with a warning. |
| `void ImportFromString(string aText)` | `void` | Reads a calendar. Files and streams are UTF-8, with or without BOM. Invalid UTF-8 is read as Latin-1, with a warning. |

