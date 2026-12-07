# TsgcPlannerMSProject

unit: sgcPlanner_MSProject

Add `sgcPlanner_MSProject` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcPlanner_MSProject

**TsgcPlannerMSProject** imports and exports Microsoft Project XML files (MSPDI), the XML format Microsoft Project saves and opens, into and from a TsgcPlannerData. It is part of the Registered edition (SGC_PLANNER_ADVANCED).

- Tasks become items: the Id is the UID, the outline gives ParentId, and the dates, progress, milestone, manual flag, constraint and baseline follow the file. Predecessor links become dependencies with their kind and lag, and the assignments give the resources of each task. The MaxUnits of a resource gives its Capacity when it is above 0.
- The project calendar gives the work days, the working hours and the holidays, and the start date of the project gives ProjectStart.
- Only the ASAP and start no earlier than constraints exist in sgcPlanner. Must start on is read as start no earlier than, and the other constraint types as ASAP, each with a warning.
- The export writes one Standard calendar, the tasks in outline order, the links and the resources. Status, tags, colour, rank, all-day and recurrence are not written.
- A document that is not well formed raises EsgcPlannerError with the line, and leaves the data unchanged.

### Example: Opening and saving a Microsoft Project file

```pascal
uses
  SysUtils, Classes, Dialogs,
  sgcPlanner_Data, sgcPlanner_MSProject;

procedure OpenProject(aData: TsgcPlannerData; const aFileName: string);
var
  oProject: TsgcPlannerMSProject;
begin
  oProject := TsgcPlannerMSProject.Create(nil);
  try
    oProject.Data := aData;
    // tasks, links, calendar and project start from the file
    oProject.ImportMode := pmiReplace;
    oProject.ImportFromFile(aFileName);
    if oProject.WarningCount > 0 then
      ShowMessage(Format('%d warnings', [oProject.WarningCount]));
  finally
    oProject.Free;
  end;
end;

procedure SaveProject(aData: TsgcPlannerData; const aFileName: string);
var
  oProject: TsgcPlannerMSProject;
begin
  oProject := TsgcPlannerMSProject.Create(nil);
  try
    oProject.Data := aData;
    oProject.ExportToFile(aFileName);
  finally
    oProject.Free;
  end;
end;
```

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `WarningCount: Integer (read-only)` | `Integer` | `__property int WarningCount /* read-only */;` | Public, read only. The warnings of the last import. |
| `Data: TsgcPlannerData` | [TsgcPlannerData](../types/TsgcPlannerData.md) | `__property TsgcPlannerData * Data;` | The data to import into or export from. |
| `ImportMode: TsgcPlannerMSProjectImportMode` | [TsgcPlannerMSProjectImportMode](../types/TsgcPlannerMSProjectImportMode.md) | `__property TsgcPlannerMSProjectImportMode ImportMode;` | pmiReplace (default) deletes the items and links and takes the calendar and the project start from the file. Resources and statuses are kept, and the resources of the file are added. pmiMerge keeps the calendar and ProjectStart, updates the items with the same Id and adds the others. |

## Events

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `OnImportWarning: TsgcPlannerMSProjectWarningEvent` | [TsgcPlannerMSProjectWarningEvent](../types/TsgcPlannerMSProjectWarningEvent.md) | `__property TsgcPlannerMSProjectWarningEvent OnImportWarning;` | A part of the file that was read approximately: aLine and aMessage. |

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
| `ImportFromString` | Reads a project. Files and streams are UTF-8, with or without BOM. |
| `ImportFromStream` | Reads a project. Files and streams are UTF-8, with or without BOM. |
| `ImportFromFile` | Reads a project. Files and streams are UTF-8, with or without BOM. |
| `ExportToString` | The data as MSPDI text. |
| `ExportToStream` | Writes the data as a project. |
| `ExportToFile` | Writes the data as a project. |

## Method details

### ImportFromString

Reads a project. Files and streams are UTF-8, with or without BOM.

```pascal
procedure ImportFromString(const aText: string);
```

```cpp
void __fastcall ImportFromString(const UnicodeString aText);
```

### ImportFromStream

Reads a project. Files and streams are UTF-8, with or without BOM.

```pascal
procedure ImportFromStream(aStream: TStream);
```

```cpp
void __fastcall ImportFromStream(TStream * aStream);
```

### ImportFromFile

Reads a project. Files and streams are UTF-8, with or without BOM.

```pascal
procedure ImportFromFile(const aFileName: string);
```

```cpp
void __fastcall ImportFromFile(const UnicodeString aFileName);
```

### ExportToString

The data as MSPDI text.

```pascal
function ExportToString: string;
```

```cpp
UnicodeString __fastcall ExportToString();
```

**Returns:** string

### ExportToStream

Writes the data as a project.

```pascal
procedure ExportToStream(aStream: TStream);
```

```cpp
void __fastcall ExportToStream(TStream * aStream);
```

### ExportToFile

Writes the data as a project.

```pascal
procedure ExportToFile(const aFileName: string);
```

```cpp
void __fastcall ExportToFile(const UnicodeString aFileName);
```

