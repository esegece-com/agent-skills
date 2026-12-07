# TsgcGridLogModel

namespace: esegece.sgcGrid
assembly: esegece.sgcGrid
host: none (model, shared by every host)
delphi: TsgcGridLogModel (unit sgcGrid_Log)

Add `using esegece.sgcGrid;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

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

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `int Capacity { get; set; }` | `int` | The number of lines kept, 10000 by default, at least 1. When the ring is full the oldest line is overwritten. A change keeps the newest lines and rebuilds the view. |
| `TsgcGridLogLevels FilterLevels { get; set; }` | [TsgcGridLogLevels](../types/TsgcGridLogLevels.md) | The levels in the view, all six by default. An empty set passes nothing. |
| `TsgcGridLogStrings FilterSources { get; set; }` | [TsgcGridLogStrings](../types/TsgcGridLogStrings.md) | The sources in the view, one per line, an exact match that is not case sensitive. Empty passes every source. |
| `string FilterText { get; set; }` | `string` | Keeps the lines whose source or message contains the text, not case sensitive. Empty passes every line. |
| `int NotifyInterval { get; set; }` | `int` | Milliseconds between two change notices, 50 by default. 0 raises the notice at the end of each outermost change, in the thread that made it. |
| `TsgcGridLogChangeEvent OnChange { get; set; }` | [TsgcGridLogChangeEvent](../types/TsgcGridLogChangeEvent.md) | The view changed since the previous notice: aAdded lines entered it and aDropped left it. aReset True means the view was rebuilt (Clear, a filter or Capacity), so read it again; aAdded and aDropped are then 0. In the main thread when NotifyInterval is above 0. |
| `TsgcGridLogGetTimeEvent OnGetTime { get; set; }` | [TsgcGridLogGetTimeEvent](../types/TsgcGridLogGetTimeEvent.md) | Replaces the clock, for example to log in UTC or to give tests a fixed time. |
| `TsgcGridLogErrorEvent OnMessageError { get; set; }` | [TsgcGridLogErrorEvent](../types/TsgcGridLogErrorEvent.md) | ApplyMessage received an invalid message. Registered edition only. |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `void AddListener(TsgcGridLogChangeEvent aListener)` | `void` | Register a TsgcGridLogChangeEvent that runs before OnChange. The link uses them. |
| `long Append(TsgcGridLogLevel aLevel, string aSource, string aMessage)` | `long` | Adds a line and returns its Seq. Any thread. aTime 0 takes GetTime. |
| `long Append(TsgcGridLogLevel aLevel, string aSource, string aMessage, DateTime aTime)` | `long` | Adds a line and returns its Seq. Any thread. aTime 0 takes GetTime. |
| `long Append(TsgcGridLogLevel aLevel, string aSource, string aMessage, string aProperties, DateTime aTime)` | `long` | Adds a line and returns its Seq. Any thread. aTime 0 takes GetTime. |
| `long AppendEntry(TsgcGridLogEntry aEntry)` | `long` | Adds a TsgcGridLogEntry and returns its Seq. The Seq of aEntry is ignored and a Time of 0 takes GetTime. |
| `bool ApplyLiveMessage(TsgcUIJSONNode aNode)` | `bool` | |
| `int ApplyMessage(string aText)` | `int` | Registered edition only. Applies one live JSON message (text, or a node already parsed with sgcUICore_JSON) from any thread. Returns the lines added, 0 for clear or a message of another type, -1 for an invalid message. |
| `int ApplyMessageNode(TsgcUIJSONNode aNode)` | `int` | Registered edition only. Applies one live JSON message (text, or a node already parsed with sgcUICore_JSON) from any thread. Returns the lines added, 0 for clear or a message of another type, -1 for an invalid message. |
| `void BeginUpdate()` | `void` | Nest a batch: one change notice for the outermost EndUpdate. |
| `void Clear()` | `void` | Removes every line and starts Seq and DroppedCount again. |
| `int Count()` | `int` | The retained lines, 0 is the oldest. An index out of range returns an entry with Seq 0. |
| `void DispatchChanges()` | `void` | Main thread: sends the totals since the previous notice to the listeners, then OnChange. The ticker calls it; a test or a console program may call it too. |
| `long DroppedCount()` | `long` | The retained lines of a level, for counters on a toolbar, and the lines that left the ring since Clear. |
| `void EndUpdate()` | `void` | Nest a batch: one change notice for the outermost EndUpdate. |
| `TsgcGridLogEntry Entries(int aIndex)` | [TsgcGridLogEntry](../types/TsgcGridLogEntry.md) | The retained lines, 0 is the oldest. An index out of range returns an entry with Seq 0. |
| `bool FindSeq(long aSeq, out TsgcGridLogEntry aEntry)` | `bool` | The Seq of the oldest retained line (NextSeq when the model is empty), the Seq of the next line, and the line of a Seq while it is still in the ring. |
| `long FirstSeq()` | `long` | The Seq of the oldest retained line (NextSeq when the model is empty), the Seq of the next line, and the line of a Seq while it is still in the ring. |
| `DateTime GetTime()` | `DateTime` | OnGetTime, else Now. Virtual. No other code of the model reads the clock. |
| `int LevelCount(TsgcGridLogLevel aLevel)` | `int` | The retained lines of a level, for counters on a toolbar, and the lines that left the ring since Clear. |
| `void Lock()` | `void` | Hold the lock of the model for several reads that must see the same lines. |
| `bool Matches(TsgcGridLogEntry aEntry)` | `bool` | True when a line passes the current filter. |
| `long NextSeq()` | `long` | The Seq of the oldest retained line (NextSeq when the model is empty), the Seq of the next line, and the line of a Seq while it is still in the ring. |
| `void RemoveListener(TsgcGridLogChangeEvent aListener)` | `void` | Register a TsgcGridLogChangeEvent that runs before OnChange. The link uses them. |
| `string SaveToCSV(bool aFilteredOnly, char aDelimiter)` | `string` | The retained lines as text, oldest first. aFilteredOnly True keeps only the view. The formats are described in Log Viewer. |
| `void SaveToCSVFile(string aFileName, bool aFilteredOnly, char aDelimiter)` | `void` | The same, written to a file as UTF-8 without a BOM. |
| `string SaveToJSON(bool aFilteredOnly)` | `string` | The retained lines as text, oldest first. aFilteredOnly True keeps only the view. The formats are described in Log Viewer. |
| `void SaveToJSONFile(string aFileName, bool aFilteredOnly)` | `void` | The same, written to a file as UTF-8 without a BOM. |
| `string SaveToText(bool aFilteredOnly)` | `string` | The retained lines as text, oldest first. aFilteredOnly True keeps only the view. The formats are described in Log Viewer. |
| `void SaveToTextFile(string aFileName, bool aFilteredOnly)` | `void` | The same, written to a file as UTF-8 without a BOM. |
| `void SetMinLevel(TsgcGridLogLevel aLevel)` | `void` | Sets FilterLevels to aLevel and every level above it. |
| `void Unlock()` | `void` | Hold the lock of the model for several reads that must see the same lines. |
| `int ViewCount()` | `int` | The filtered view, 0 is the oldest. This is what the link shows. |
| `TsgcGridLogEntry ViewEntry(int aIndex)` | [TsgcGridLogEntry](../types/TsgcGridLogEntry.md) | The filtered view, 0 is the oldest. This is what the link shows. |
| `long ViewSeq(int aIndex)` | `long` | The filtered view, 0 is the oldest. This is what the link shows. |

