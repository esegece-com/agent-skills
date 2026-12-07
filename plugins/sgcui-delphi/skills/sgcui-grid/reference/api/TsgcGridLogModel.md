# TsgcGridLogModel

unit: sgcGrid_Log

Add `sgcGrid_Log` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

**Classes:** TsgcGridLogModel and the record TsgcGridLogEntry (unit sgcGrid_Log). In .NET: TsgcGridLogModel and the struct TsgcGridLogEntry in the namespace esegece.sgcGrid, see .NET Classes.

A non-visual component that keeps a log: the newest Capacity lines in a ring buffer, a filtered view of them, counters per level and exports to text, JSON and CSV. Lines are added from any thread and the model tells its listeners in batches, never once per line. It is on the SGC Grid page of the component palette, and a TsgcGridLogLink shows it in a grid. See Log Viewer for the levels, the formats and the threading.

The model is in every edition, Community included. ApplyMessage and ApplyMessageNode are part of the Registered edition only (OnMessageError stays published in Community and never fires), see Editions.

### TsgcGridLogEntry

| Field | Type | Description |
| --- | --- | --- |
| Seq | Int64 | The sequence number, 1 for the first line after Clear and one more for every line. 0 marks an entry that was not found. |
| Time | TDateTime | The time of the line. Append without a time, or with 0, takes GetTime. |
| Level | TsgcGridLogLevel | gllTrace, gllDebug, gllInfo, gllWarning, gllError or gllFatal. |
| Source | string | Where the line comes from, such as api or db. May be empty. |
| Message | string | The text of the line. |
| Properties | string | name=value lines separated by a line feed (#10); empty when the line has none. GetProperty reads one value. |

### Example

```pascal
uses
  SysUtils, Classes, Dialogs,
  sgcGrid_Log;

procedure ModelTour(aModel: TsgcGridLogModel; const aFolder: string);
var
  vEntry: TsgcGridLogEntry;
begin
  aModel.BeginUpdate;
  try
    aModel.Append(gllInfo, 'db', 'Connected');
    // properties are name=value lines separated by #10
    aModel.Append(gllError, 'db', 'Query timeout',
      'query=orders' + #10 + 'ms=30000', 0);
    aModel.Append(gllDebug, 'cache', 'Miss orders:42');
  finally
    // one change notice for the three lines
    aModel.EndUpdate;
  end;
  // the view: sources db and api, warnings and above, "timeout" in the text
  aModel.FilterSources.Text := 'db' + sLineBreak + 'api';
  aModel.SetMinLevel(gllWarning);
  aModel.FilterText := 'timeout';
  if aModel.ViewCount > 0 then
  begin
    vEntry := aModel.ViewEntry(aModel.ViewCount - 1);
    ShowMessage(vEntry.Message + ', ' + TsgcGridLogModel.GetProperty(vEntry,
      'ms') + ' ms');
  end;
  ShowMessage(IntToStr(aModel.LevelCount(gllError)) + ' errors, ' +
    IntToStr(aModel.DroppedCount) + ' lines dropped');
  // only the view, with a semicolon as the delimiter
  aModel.SaveToCSVFile(aFolder + 'db_errors.csv', True, ';');
end;
```

```cpp
#include <vcl.h>
#include "sgcGrid_Log.hpp"

void ModelTour(TsgcGridLogModel *aModel, const String aFolder)
{
  aModel->BeginUpdate();
  try
  {
    aModel->Append(gllInfo, "db", "Connected");
    // properties are name=value lines separated by a line feed
    aModel->Append(gllError, "db", "Query timeout",
      "query=orders\nms=30000", 0);
    aModel->Append(gllDebug, "cache", "Miss orders:42");
  }
  __finally
  {
    // one change notice for the three lines
    aModel->EndUpdate();
  }
  // the view: sources db and api, warnings and above, "timeout" in the text
  aModel->FilterSources->Text = "db\r\napi";
  aModel->SetMinLevel(gllWarning);
  aModel->FilterText = "timeout";
  if (aModel->ViewCount() > 0)
  {
    TsgcGridLogEntry vEntry = aModel->ViewEntry(aModel->ViewCount() - 1);
    ShowMessage(vEntry.Message + ", " +
      TsgcGridLogModel::GetProperty(vEntry, "ms") + " ms");
  }
  ShowMessage(IntToStr(aModel->LevelCount(gllError)) + " errors, " +
    IntToStr(aModel->DroppedCount()) + " lines dropped");
  // only the view, with a semicolon as the delimiter
  aModel->SaveToCSVFile(aFolder + "db_errors.csv", true, ';');
}
```

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `Capacity: Integer` | `Integer` | `__property int Capacity;` | The number of lines kept, 10000 by default, at least 1. When the ring is full the oldest line is overwritten. A change keeps the newest lines and rebuilds the view. |
| `FilterLevels: TsgcGridLogLevels` | `TsgcGridLogLevels` | `__property TsgcGridLogLevels FilterLevels;` | The levels in the view, all six by default. An empty set passes nothing. |
| `FilterSources: TStrings` | `TStrings` | `__property TStrings * FilterSources;` | The sources in the view, one per line, an exact match that is not case sensitive. Empty passes every source. |
| `FilterText: string` | `string` | `__property UnicodeString FilterText;` | Keeps the lines whose source or message contains the text, not case sensitive. Empty passes every line. |
| `NotifyInterval: Integer` | `Integer` | `__property int NotifyInterval;` | Milliseconds between two change notices, 50 by default. 0 raises the notice at the end of each outermost change, in the thread that made it. |

## Events

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `OnGetTime: TsgcGridLogGetTimeEvent` | [TsgcGridLogGetTimeEvent](../types/TsgcGridLogGetTimeEvent.md) | `__property TsgcGridLogGetTimeEvent OnGetTime;` | Replaces the clock, for example to log in UTC or to give tests a fixed time. |
| `OnChange: TsgcGridLogChangeEvent` | [TsgcGridLogChangeEvent](../types/TsgcGridLogChangeEvent.md) | `__property TsgcGridLogChangeEvent OnChange;` | The view changed since the previous notice: aAdded lines entered it and aDropped left it. aReset True means the view was rebuilt (Clear, a filter or Capacity), so read it again; aAdded and aDropped are then 0. In the main thread when NotifyInterval is above 0. |
| `OnMessageError: TsgcGridLogErrorEvent` | [TsgcGridLogErrorEvent](../types/TsgcGridLogErrorEvent.md) | `__property TsgcGridLogErrorEvent OnMessageError;` | ApplyMessage received an invalid message. Registered edition only. |

## Methods

Delphi

```pascal
function Append(aLevel: TsgcGridLogLevel; const aSource, aMessage: string): Int64;
function Append(aLevel: TsgcGridLogLevel; const aSource, aMessage: string; aTime: TDateTime): Int64;
function Append(aLevel: TsgcGridLogLevel; const aSource, aMessage, aProperties: string; aTime: TDateTime): Int64;
function AppendEntry(const aEntry: TsgcGridLogEntry): Int64;
procedure Clear;
procedure BeginUpdate;
procedure EndUpdate;
function Count: Integer;
function Entries(aIndex: Integer): TsgcGridLogEntry;
function FirstSeq: Int64;
function NextSeq: Int64;
function FindSeq(aSeq: Int64; out aEntry: TsgcGridLogEntry): Boolean;
function ViewCount: Integer;
function ViewEntry(aIndex: Integer): TsgcGridLogEntry;
function ViewSeq(aIndex: Integer): Int64;
function Matches(const aEntry: TsgcGridLogEntry): Boolean;
procedure SetMinLevel(aLevel: TsgcGridLogLevel);
function LevelCount(aLevel: TsgcGridLogLevel): Integer;
function DroppedCount: Int64;
class function GetProperty(const aEntry: TsgcGridLogEntry; const aName: string): string;
function GetTime: TDateTime;
procedure DispatchChanges;
procedure AddListener(aListener: TsgcGridLogChangeEvent);
procedure RemoveListener(aListener: TsgcGridLogChangeEvent);
procedure Lock;
procedure Unlock;
function SaveToText(aFilteredOnly: Boolean = False): string;
procedure SaveToTextFile(const aFileName: string; aFilteredOnly: Boolean = False);
function SaveToJSON(aFilteredOnly: Boolean = False): string;
procedure SaveToJSONFile(const aFileName: string; aFilteredOnly: Boolean = False);
function SaveToCSV(aFilteredOnly: Boolean = False; aDelimiter: Char = ','): string;
procedure SaveToCSVFile(const aFileName: string; aFilteredOnly: Boolean = False; aDelimiter: Char = ',');
function ApplyMessage(const aText: string): Integer;
function ApplyMessageNode(aNode: TsgcUIJSONNode): Integer;
function ApplyLiveMessage(aNode: TsgcUIJSONNode): Boolean;
```

C++Builder

```cpp
long long __fastcall Append(TsgcGridLogLevel aLevel, const UnicodeString aSource, const UnicodeString aMessage);
long long __fastcall Append(TsgcGridLogLevel aLevel, const UnicodeString aSource, const UnicodeString aMessage, System::TDateTime aTime);
long long __fastcall Append(TsgcGridLogLevel aLevel, const UnicodeString aSource, const UnicodeString aMessage, const UnicodeString aProperties, System::TDateTime aTime);
long long __fastcall AppendEntry(const TsgcGridLogEntry &aEntry);
void __fastcall Clear();
void __fastcall BeginUpdate();
void __fastcall EndUpdate();
int __fastcall Count();
TsgcGridLogEntry __fastcall Entries(int aIndex);
long long __fastcall FirstSeq();
long long __fastcall NextSeq();
bool __fastcall FindSeq(long long aSeq, TsgcGridLogEntry &aEntry);
int __fastcall ViewCount();
TsgcGridLogEntry __fastcall ViewEntry(int aIndex);
long long __fastcall ViewSeq(int aIndex);
bool __fastcall Matches(const TsgcGridLogEntry &aEntry);
void __fastcall SetMinLevel(TsgcGridLogLevel aLevel);
int __fastcall LevelCount(TsgcGridLogLevel aLevel);
long long __fastcall DroppedCount();
static UnicodeString __fastcall GetProperty(const TsgcGridLogEntry &aEntry, const UnicodeString aName);
System::TDateTime __fastcall GetTime();
void __fastcall DispatchChanges();
void __fastcall AddListener(TsgcGridLogChangeEvent aListener);
void __fastcall RemoveListener(TsgcGridLogChangeEvent aListener);
void __fastcall Lock();
void __fastcall Unlock();
UnicodeString __fastcall SaveToText(bool aFilteredOnly = False);
void __fastcall SaveToTextFile(const UnicodeString aFileName, bool aFilteredOnly = False);
UnicodeString __fastcall SaveToJSON(bool aFilteredOnly = False);
void __fastcall SaveToJSONFile(const UnicodeString aFileName, bool aFilteredOnly = False);
UnicodeString __fastcall SaveToCSV(bool aFilteredOnly = False, wchar_t aDelimiter = ',');
void __fastcall SaveToCSVFile(const UnicodeString aFileName, bool aFilteredOnly = False, wchar_t aDelimiter = ',');
int __fastcall ApplyMessage(const UnicodeString aText);
int __fastcall ApplyMessageNode(TsgcUIJSONNode * aNode);
bool __fastcall ApplyLiveMessage(TsgcUIJSONNode * aNode);
```

| Methods | Description |
| --- | --- |
| `Append` | Adds a line and returns its Seq. Any thread. aTime 0 takes GetTime. |
| `AppendEntry` | Adds a TsgcGridLogEntry and returns its Seq. The Seq of aEntry is ignored and a Time of 0 takes GetTime. |
| `Clear` | Removes every line and starts Seq and DroppedCount again. |
| `BeginUpdate` | Nest a batch: one change notice for the outermost EndUpdate. |
| `EndUpdate` | Nest a batch: one change notice for the outermost EndUpdate. |
| `Count` | The retained lines, 0 is the oldest. An index out of range returns an entry with Seq 0. |
| `Entries` | The retained lines, 0 is the oldest. An index out of range returns an entry with Seq 0. |
| `FirstSeq` | The Seq of the oldest retained line (NextSeq when the model is empty), the Seq of the next line, and the line of a Seq while it is still in the ring. |
| `NextSeq` | The Seq of the oldest retained line (NextSeq when the model is empty), the Seq of the next line, and the line of a Seq while it is still in the ring. |
| `FindSeq` | The Seq of the oldest retained line (NextSeq when the model is empty), the Seq of the next line, and the line of a Seq while it is still in the ring. |
| `ViewCount` | The filtered view, 0 is the oldest. This is what the link shows. |
| `ViewEntry` | The filtered view, 0 is the oldest. This is what the link shows. |
| `ViewSeq` | The filtered view, 0 is the oldest. This is what the link shows. |
| `Matches` | True when a line passes the current filter. |
| `SetMinLevel` | Sets FilterLevels to aLevel and every level above it. |
| `LevelCount` | The retained lines of a level, for counters on a toolbar, and the lines that left the ring since Clear. |
| `DroppedCount` | The retained lines of a level, for counters on a toolbar, and the lines that left the ring since Clear. |
| `GetProperty` | Class function: the value of the property aName of a line (name not case sensitive), empty when absent. |
| `GetTime` | OnGetTime, else Now. Virtual. No other code of the model reads the clock. |
| `DispatchChanges` | Main thread: sends the totals since the previous notice to the listeners, then OnChange. The ticker calls it; a test or a console program may call it too. |
| `AddListener` | Register a TsgcGridLogChangeEvent that runs before OnChange. The link uses them. |
| `RemoveListener` | Register a TsgcGridLogChangeEvent that runs before OnChange. The link uses them. |
| `Lock` | Hold the lock of the model for several reads that must see the same lines. |
| `Unlock` | Hold the lock of the model for several reads that must see the same lines. |
| `SaveToText` | The retained lines as text, oldest first. aFilteredOnly True keeps only the view. The formats are described in Log Viewer. |
| `SaveToTextFile` | The same, written to a file as UTF-8 without a BOM. |
| `SaveToJSON` | The retained lines as text, oldest first. aFilteredOnly True keeps only the view. The formats are described in Log Viewer. |
| `SaveToJSONFile` | The same, written to a file as UTF-8 without a BOM. |
| `SaveToCSV` | The retained lines as text, oldest first. aFilteredOnly True keeps only the view. The formats are described in Log Viewer. |
| `SaveToCSVFile` | The same, written to a file as UTF-8 without a BOM. |
| `ApplyMessage` | Registered edition only. Applies one live JSON message (text, or a node already parsed with sgcUICore_JSON) from any thread. Returns the lines added, 0 for clear or a message of another type, -1 for an invalid message. |
| `ApplyMessageNode` | Registered edition only. Applies one live JSON message (text, or a node already parsed with sgcUICore_JSON) from any thread. Returns the lines added, 0 for clear or a message of another type, -1 for an invalid message. |

## Method details

### Append

Adds a line and returns its Seq. Any thread. aTime 0 takes GetTime.

```pascal
function Append(aLevel: TsgcGridLogLevel; const aSource, aMessage: string): Int64;
function Append(aLevel: TsgcGridLogLevel; const aSource, aMessage: string; aTime: TDateTime): Int64;
function Append(aLevel: TsgcGridLogLevel; const aSource, aMessage, aProperties: string; aTime: TDateTime): Int64;
```

```cpp
long long __fastcall Append(TsgcGridLogLevel aLevel, const UnicodeString aSource, const UnicodeString aMessage);
long long __fastcall Append(TsgcGridLogLevel aLevel, const UnicodeString aSource, const UnicodeString aMessage, System::TDateTime aTime);
long long __fastcall Append(TsgcGridLogLevel aLevel, const UnicodeString aSource, const UnicodeString aMessage, const UnicodeString aProperties, System::TDateTime aTime);
```

### AppendEntry

Adds a TsgcGridLogEntry and returns its Seq. The Seq of aEntry is ignored and a Time of 0 takes GetTime.

```pascal
function AppendEntry(const aEntry: TsgcGridLogEntry): Int64;
```

```cpp
long long __fastcall AppendEntry(const TsgcGridLogEntry &aEntry);
```

### Clear

Removes every line and starts Seq and DroppedCount again.

```pascal
procedure Clear;
```

```cpp
void __fastcall Clear();
```

### BeginUpdate

Nest a batch: one change notice for the outermost EndUpdate.

```pascal
procedure BeginUpdate;
```

```cpp
void __fastcall BeginUpdate();
```

### EndUpdate

Nest a batch: one change notice for the outermost EndUpdate.

```pascal
procedure EndUpdate;
```

```cpp
void __fastcall EndUpdate();
```

### Count

The retained lines, 0 is the oldest. An index out of range returns an entry with Seq 0.

```pascal
function Count: Integer;
```

```cpp
int __fastcall Count();
```

### Entries

The retained lines, 0 is the oldest. An index out of range returns an entry with Seq 0.

```pascal
function Entries(aIndex: Integer): TsgcGridLogEntry;
```

```cpp
TsgcGridLogEntry __fastcall Entries(int aIndex);
```

### FirstSeq

The Seq of the oldest retained line (NextSeq when the model is empty), the Seq of the next line, and the line of a Seq while it is still in the ring.

```pascal
function FirstSeq: Int64;
```

```cpp
long long __fastcall FirstSeq();
```

### NextSeq

The Seq of the oldest retained line (NextSeq when the model is empty), the Seq of the next line, and the line of a Seq while it is still in the ring.

```pascal
function NextSeq: Int64;
```

```cpp
long long __fastcall NextSeq();
```

### FindSeq

The Seq of the oldest retained line (NextSeq when the model is empty), the Seq of the next line, and the line of a Seq while it is still in the ring.

```pascal
function FindSeq(aSeq: Int64; out aEntry: TsgcGridLogEntry): Boolean;
```

```cpp
bool __fastcall FindSeq(long long aSeq, TsgcGridLogEntry &aEntry);
```

### ViewCount

The filtered view, 0 is the oldest. This is what the link shows.

```pascal
function ViewCount: Integer;
```

```cpp
int __fastcall ViewCount();
```

### ViewEntry

The filtered view, 0 is the oldest. This is what the link shows.

```pascal
function ViewEntry(aIndex: Integer): TsgcGridLogEntry;
```

```cpp
TsgcGridLogEntry __fastcall ViewEntry(int aIndex);
```

### ViewSeq

The filtered view, 0 is the oldest. This is what the link shows.

```pascal
function ViewSeq(aIndex: Integer): Int64;
```

```cpp
long long __fastcall ViewSeq(int aIndex);
```

### Matches

True when a line passes the current filter.

```pascal
function Matches(const aEntry: TsgcGridLogEntry): Boolean;
```

```cpp
bool __fastcall Matches(const TsgcGridLogEntry &aEntry);
```

### SetMinLevel

Sets FilterLevels to aLevel and every level above it.

```pascal
procedure SetMinLevel(aLevel: TsgcGridLogLevel);
```

```cpp
void __fastcall SetMinLevel(TsgcGridLogLevel aLevel);
```

### LevelCount

The retained lines of a level, for counters on a toolbar, and the lines that left the ring since Clear.

```pascal
function LevelCount(aLevel: TsgcGridLogLevel): Integer;
```

```cpp
int __fastcall LevelCount(TsgcGridLogLevel aLevel);
```

### DroppedCount

The retained lines of a level, for counters on a toolbar, and the lines that left the ring since Clear.

```pascal
function DroppedCount: Int64;
```

```cpp
long long __fastcall DroppedCount();
```

### GetProperty

Class function: the value of the property aName of a line (name not case sensitive), empty when absent.

```pascal
class function GetProperty(const aEntry: TsgcGridLogEntry; const aName: string): string;
```

```cpp
static UnicodeString __fastcall GetProperty(const TsgcGridLogEntry &aEntry, const UnicodeString aName);
```

### GetTime

OnGetTime, else Now. Virtual. No other code of the model reads the clock.

```pascal
function GetTime: TDateTime;
```

```cpp
System::TDateTime __fastcall GetTime();
```

### DispatchChanges

Main thread: sends the totals since the previous notice to the listeners, then OnChange. The ticker calls it; a test or a console program may call it too.

```pascal
procedure DispatchChanges;
```

```cpp
void __fastcall DispatchChanges();
```

### AddListener

Register a TsgcGridLogChangeEvent that runs before OnChange. The link uses them.

```pascal
procedure AddListener(aListener: TsgcGridLogChangeEvent);
```

```cpp
void __fastcall AddListener(TsgcGridLogChangeEvent aListener);
```

### RemoveListener

Register a TsgcGridLogChangeEvent that runs before OnChange. The link uses them.

```pascal
procedure RemoveListener(aListener: TsgcGridLogChangeEvent);
```

```cpp
void __fastcall RemoveListener(TsgcGridLogChangeEvent aListener);
```

### Lock

Hold the lock of the model for several reads that must see the same lines.

```pascal
procedure Lock;
```

```cpp
void __fastcall Lock();
```

### Unlock

Hold the lock of the model for several reads that must see the same lines.

```pascal
procedure Unlock;
```

```cpp
void __fastcall Unlock();
```

### SaveToText

The retained lines as text, oldest first. aFilteredOnly True keeps only the view. The formats are described in Log Viewer.

```pascal
function SaveToText(aFilteredOnly: Boolean = False): string;
```

```cpp
UnicodeString __fastcall SaveToText(bool aFilteredOnly = False);
```

### SaveToTextFile

The same, written to a file as UTF-8 without a BOM.

```pascal
procedure SaveToTextFile(const aFileName: string; aFilteredOnly: Boolean = False);
```

```cpp
void __fastcall SaveToTextFile(const UnicodeString aFileName, bool aFilteredOnly = False);
```

### SaveToJSON

The retained lines as text, oldest first. aFilteredOnly True keeps only the view. The formats are described in Log Viewer.

```pascal
function SaveToJSON(aFilteredOnly: Boolean = False): string;
```

```cpp
UnicodeString __fastcall SaveToJSON(bool aFilteredOnly = False);
```

### SaveToJSONFile

The same, written to a file as UTF-8 without a BOM.

```pascal
procedure SaveToJSONFile(const aFileName: string; aFilteredOnly: Boolean = False);
```

```cpp
void __fastcall SaveToJSONFile(const UnicodeString aFileName, bool aFilteredOnly = False);
```

### SaveToCSV

The retained lines as text, oldest first. aFilteredOnly True keeps only the view. The formats are described in Log Viewer.

```pascal
function SaveToCSV(aFilteredOnly: Boolean = False; aDelimiter: Char = ','): string;
```

```cpp
UnicodeString __fastcall SaveToCSV(bool aFilteredOnly = False, wchar_t aDelimiter = ',');
```

### SaveToCSVFile

The same, written to a file as UTF-8 without a BOM.

```pascal
procedure SaveToCSVFile(const aFileName: string; aFilteredOnly: Boolean = False; aDelimiter: Char = ',');
```

```cpp
void __fastcall SaveToCSVFile(const UnicodeString aFileName, bool aFilteredOnly = False, wchar_t aDelimiter = ',');
```

### ApplyMessage

Registered edition only. Applies one live JSON message (text, or a node already parsed with sgcUICore_JSON) from any thread. Returns the lines added, 0 for clear or a message of another type, -1 for an invalid message.

```pascal
function ApplyMessage(const aText: string): Integer;
```

```cpp
int __fastcall ApplyMessage(const UnicodeString aText);
```

### ApplyMessageNode

Registered edition only. Applies one live JSON message (text, or a node already parsed with sgcUICore_JSON) from any thread. Returns the lines added, 0 for clear or a message of another type, -1 for an invalid message.

```pascal
function ApplyMessageNode(aNode: TsgcUIJSONNode): Integer;
```

```cpp
int __fastcall ApplyMessageNode(TsgcUIJSONNode * aNode);
```

