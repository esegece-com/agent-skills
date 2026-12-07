# TsgcPlannerMSProject

namespace: esegece.sgcPlanner
assembly: esegece.sgcPlanner
host: none (model, shared by every host)
delphi: TsgcPlannerMSProject (unit sgcPlanner_MSProject)

Add `using esegece.sgcPlanner;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcPlanner_MSProject

**TsgcPlannerMSProject** imports and exports Microsoft Project XML files (MSPDI), the XML format Microsoft Project saves and opens, into and from a TsgcPlannerData. It is part of the Registered edition (SGC_PLANNER_ADVANCED).

- Tasks become items: the Id is the UID, the outline gives ParentId, and the dates, progress, milestone, manual flag, constraint and baseline follow the file. Predecessor links become dependencies with their kind and lag, and the assignments give the resources of each task. The MaxUnits of a resource gives its Capacity when it is above 0.
- The project calendar gives the work days, the working hours and the holidays, and the start date of the project gives ProjectStart.
- Only the ASAP and start no earlier than constraints exist in sgcPlanner. Must start on is read as start no earlier than, and the other constraint types as ASAP, each with a warning.
- The export writes one Standard calendar, the tasks in outline order, the links and the resources. Status, tags, colour, rank, all-day and recurrence are not written.
- A document that is not well formed raises EsgcPlannerError with the line, and leaves the data unchanged.

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `TsgcPlannerData Data { get; set; }` | `TsgcPlannerData` | The data to import into or export from. |
| `TsgcPlannerMSProjectImportMode ImportMode { get; set; }` | [TsgcPlannerMSProjectImportMode](../types/TsgcPlannerMSProjectImportMode.md) | pmiReplace (default) deletes the items and links and takes the calendar and the project start from the file. Resources and statuses are kept, and the resources of the file are added. pmiMerge keeps the calendar and ProjectStart, updates the items with the same Id and adds the others. |
| `TsgcPlannerMSProjectWarningEvent OnImportWarning { get; set; }` | [TsgcPlannerMSProjectWarningEvent](../types/TsgcPlannerMSProjectWarningEvent.md) | A part of the file that was read approximately: aLine and aMessage. |
| `object Owner { get; }` | `object` | |
| `int WarningCount { get; }` | `int` | Public, read only. The warnings of the last import. |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `void ExportToFile(string aFileName)` | `void` | Writes the data as a project. |
| `void ExportToStream(Stream aStream)` | `void` | Writes the data as a project. |
| `string ExportToString()` | `string` | The data as MSPDI text. |
| `void ImportFromFile(string aFileName)` | `void` | Reads a project. Files and streams are UTF-8, with or without BOM. |
| `void ImportFromStream(Stream aStream)` | `void` | Reads a project. Files and streams are UTF-8, with or without BOM. |
| `void ImportFromString(string aText)` | `void` | Reads a project. Files and streams are UTF-8, with or without BOM. |

