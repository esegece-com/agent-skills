# TsgcGridLogLink

unit: sgcGrid_LogLink

Add `sgcGrid_LogLink` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

**Classes:** TsgcGridLogLink, TsgcGridLogColors, TsgcGridLogHighlight and TsgcGridLogHighlights (unit sgcGrid_LogLink). In .NET: the same class names in the namespace esegece.sgcGrid, see .NET Classes.

A non-visual component that shows a TsgcGridLogModel in a grid. It puts the data of Grid in virtual mode, reads the cells from the filtered view of the model, colours the lines by level with format rules, applies the highlights, follows the tail and pauses. The link has no framework code, so the VCL grid and the FMX grid show the same log. It is on the SGC Grid page of the component palette.

The link is in every edition, Community included.

### Columns and cells

- The captions of the log columns are translated and change with the application language. The Seq column is captioned Line.
- The Level column shows the translated level name, the Time column a TDateTime in TimeFormat, and the Properties column the properties as name=value pairs separated by a semicolon.
- The cells are read when they are painted, so a line costs nothing until it is on screen. The grid shows the lines oldest first.
- The link never writes rows, so the column filters, the filter row and Only matches of the find panel have no effect. Filter with the model.

### Colours

The link inserts its rules at the start of FormatRules, so rules the application adds after them win. There is one rule per level on the hidden LevelCode column; error and fatal lines are bold, and fatal lines also get the FatalBack background. A colour of Colors that is 0 is taken from the theme of the grid: the muted text colour for trace and debug, the information, warning and error colours for info, warning and error, and the text on accent colour on the error colour for fatal. A change of theme recolours the rules. ResolveColor returns the colour in use for an entry of TsgcGridLogColorEntry.

### Highlights

| Property | Description |
| --- | --- |
| Text | The text to find, or the regular expression when RegEx is True. Empty never matches. |
| RegEx | True finds the regular expression anywhere in the text, with the portable subset of sgcUI described in Validation. Default False. |
| CaseSensitive | Default False. |
| Field | glfMessage (the default), glfSource, or glfAny for the source, the message or the properties. |
| BackColor, ForeColor, Bold | The look of a matching line. A colour of 0 leaves that colour unchanged. |
| Enabled | Default True. |

Highlights.Add(aText, aBackColor, aForeColor) adds a rule on the message that is not case sensitive, and AddRegEx(aPattern, aBackColor, aForeColor) a regular expression rule. Valid is False for a pattern outside the subset, and such a rule never matches. Matches(aEntry) tests a line. When several enabled highlights match, the last one wins, and a highlight wins over the level colour.

### Example

```pascal
uses
  SysUtils, Classes, StdCtrls, Clipbrd,
  sgcGrid_Log, sgcGrid_LogLink;

procedure CustomizeLink(aLink: TsgcGridLogLink);
var
  oHighlight: TsgcGridLogHighlight;
begin
  aLink.Columns := [glcTime, glcLevel, glcSource, glcMessage, glcProperties];
  aLink.TimeFormat := 'yyyy-mm-dd hh:nn:ss.zzz';
  // a fixed warning colour instead of the theme colour
  aLink.Colors.Warning := $FFB26A00;
  // every line of the payments source in bold on light blue
  oHighlight := aLink.Highlights.Add;
  oHighlight.Text := 'payments';
  oHighlight.Field := glfSource;
  oHighlight.BackColor := $FFDCEBFF;
  oHighlight.Bold := True;
end;

// a "Copy lines" command: the lines in the text export format
procedure CopyLines(aLink: TsgcGridLogLink; aFirst, aLast: Integer);
begin
  Clipboard.AsText := aLink.RowsToText(aFirst, aLast);
end;

// a details pane under the grid
procedure ShowDetails(aLink: TsgcGridLogLink; aRow: Integer; aMemo: TMemo);
var
  vEntry: TsgcGridLogEntry;
begin
  if aLink.RowEntry(aRow, vEntry) then
    aMemo.Lines.Text := vEntry.Message + sLineBreak +
      StringReplace(vEntry.Properties, #10, sLineBreak, [rfReplaceAll])
  else
    aMemo.Lines.Clear;
end;
```

```cpp
#include <vcl.h>
#include <Clipbrd.hpp>
#include "sgcGrid_Log.hpp"
#include "sgcGrid_LogLink.hpp"

void CustomizeLink(TsgcGridLogLink *aLink)
{
  aLink->Columns = TsgcGridLogColumns() << glcTime << glcLevel << glcSource
    << glcMessage << glcProperties;
  aLink->TimeFormat = "yyyy-mm-dd hh:nn:ss.zzz";
  // a fixed warning colour instead of the theme colour
  aLink->Colors->Warning = 0xFFB26A00;
  // every line of the payments source in bold on light blue
  TsgcGridLogHighlight *oHighlight = aLink->Highlights->Add();
  oHighlight->Text = "payments";
  oHighlight->Field = glfSource;
  oHighlight->BackColor = 0xFFDCEBFF;
  oHighlight->Bold = true;
}

// a "Copy lines" command: the lines in the text export format
void CopyLines(TsgcGridLogLink *aLink, int aFirst, int aLast)
{
  Clipboard()->AsText = aLink->RowsToText(aFirst, aLast);
}

// a details pane under the grid
void ShowDetails(TsgcGridLogLink *aLink, int aRow, TMemo *aMemo)
{
  TsgcGridLogEntry vEntry;
  if (aLink->RowEntry(aRow, vEntry))
    aMemo->Lines->Text = vEntry.Message + "\r\n" +
      StringReplace(vEntry.Properties, "\n", "\r\n",
      TReplaceFlags() << rfReplaceAll);
  else
    aMemo->Lines->Clear();
}
```

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `Paused: Boolean` | `Boolean` | `__property bool Paused;` | Public, run time only. Setting it calls Pause or Resume. |
| `Active: Boolean` | `Boolean` | `__property bool Active;` | Starts showing the model. The link attaches at run time only, so a .dfm or .fmx never streams its columns or rules. False restores the virtual mode and the OnGetValue of the data, and removes the columns and rules the link created. Default False. |
| `Colors: TsgcGridLogColors` | [TsgcGridLogColors](../types/TsgcGridLogColors.md) | `__property TsgcGridLogColors * Colors;` | Trace, Debug, Info, Warning, Error, Fatal and FatalBack, ARGB values. 0 (the default) takes the colour of the grid theme, see below. |
| `Columns: TsgcGridLogColumns` | `TsgcGridLogColumns` | `__property TsgcGridLogColumns Columns;` | The visible columns: glcSeq, glcTime, glcLevel, glcSource, glcMessage and glcProperties. The default is time, level, source and message; the others stay in the column chooser. |
| `CreateColumns: Boolean` | `Boolean` | `__property bool CreateColumns;` | True (the default) adds the six log columns that the grid does not have yet, with the field names Seq, Time, Level, Source, Message and Properties. False keeps the columns of the application, and the link fills only the fields that exist. The hidden helper columns LevelCode and Highlight are always added for the rules. |
| `FollowTail: Boolean` | `Boolean` | `__property bool FollowTail;` | True (the default) switches on the TailMode of the grid: the last line stays visible while the grid is at the end. Resume and ScrollToEnd scroll to the end. While the grid is scrolled up or paused, the visible lines stay in place between change notices. A line the ring drops before the next notice shows as an empty row until then, and RowEntry returns False for it. |
| `Grid: TComponent` | `TComponent` | `__property TComponent * Grid;` | The grid: a TsgcVCLGrid, a TsgcFMXGrid or any component with grid data (IsgcGridDataHost or a Data property). The rules go into its published FormatRules. |
| `Highlights: TsgcGridLogHighlights` | [TsgcGridLogHighlights](../types/TsgcGridLogHighlights.md) | `__property TsgcGridLogHighlights * Highlights;` | The highlighting rules, see below. |
| `Model: TsgcGridLogModel` | [TsgcGridLogModel](../types/TsgcGridLogModel.md) | `__property TsgcGridLogModel * Model;` | The log to show. |
| `RowColors: Boolean` | `Boolean` | `__property bool RowColors;` | True (the default) adds the six level rules. |
| `TimeFormat: string` | `string` | `__property UnicodeString TimeFormat;` | The display format of the Time column. Empty uses hh:nn:ss.zzz. |

## Events

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `OnFollowChange: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnFollowChange;` | Following changed: the user scrolled up or back to the end, or Pause, Resume or ScrollToEnd ran. For example to enable a Follow button. |

## Methods

Delphi

```pascal
procedure Pause;
procedure Resume;
function PendingCount: Integer;
function Following: Boolean;
procedure ScrollToEnd;
procedure Refresh;
function RowEntry(aRow: Integer; out aEntry: TsgcGridLogEntry): Boolean;
function RowsToText(aFirst, aLast: Integer): string;
function ResolveColor(aEntry: TsgcGridLogColorEntry): TsgcUIColor;
```

C++Builder

```cpp
void __fastcall Pause();
void __fastcall Resume();
int __fastcall PendingCount();
bool __fastcall Following();
void __fastcall ScrollToEnd();
void __fastcall Refresh();
bool __fastcall RowEntry(int aRow, TsgcGridLogEntry &aEntry);
UnicodeString __fastcall RowsToText(int aFirst, int aLast);
TsgcUIColor __fastcall ResolveColor(TsgcGridLogColorEntry aEntry);
```

| Methods | Description |
| --- | --- |
| `Pause` | Holds the number of lines shown. The new lines are counted in PendingCount. |
| `Resume` | Shows the pending lines and, with FollowTail, scrolls to the end. |
| `PendingCount` | The lines of the view that arrived while paused, 0 when not paused. |
| `Following` | True when FollowTail is True, the link is not paused and the last line of the grid is visible. |
| `ScrollToEnd` | Scrolls to the last line, so the grid follows the tail again. |
| `Refresh` | Rebuilds the columns, the rules and the number of lines shown. |
| `RowEntry` | The TsgcGridLogEntry of a grid row, for a details pane. False when the row has no line. |
| `RowsToText` | The grid rows aFirst to aLast in the text export format of the model, one line each ending with CR LF, for a Copy lines command. The application puts the text on the clipboard. |
| `ResolveColor` | Colors, else the colour of the grid theme. |

## Method details

### Pause

Holds the number of lines shown. The new lines are counted in PendingCount.

```pascal
procedure Pause;
```

```cpp
void __fastcall Pause();
```

### Resume

Shows the pending lines and, with FollowTail, scrolls to the end.

```pascal
procedure Resume;
```

```cpp
void __fastcall Resume();
```

### PendingCount

The lines of the view that arrived while paused, 0 when not paused.

```pascal
function PendingCount: Integer;
```

```cpp
int __fastcall PendingCount();
```

### Following

True when FollowTail is True, the link is not paused and the last line of the grid is visible.

```pascal
function Following: Boolean;
```

```cpp
bool __fastcall Following();
```

### ScrollToEnd

Scrolls to the last line, so the grid follows the tail again.

```pascal
procedure ScrollToEnd;
```

```cpp
void __fastcall ScrollToEnd();
```

### Refresh

Rebuilds the columns, the rules and the number of lines shown.

```pascal
procedure Refresh;
```

```cpp
void __fastcall Refresh();
```

### RowEntry

The TsgcGridLogEntry of a grid row, for a details pane. False when the row has no line.

```pascal
function RowEntry(aRow: Integer; out aEntry: TsgcGridLogEntry): Boolean;
```

```cpp
bool __fastcall RowEntry(int aRow, TsgcGridLogEntry &aEntry);
```

### RowsToText

The grid rows aFirst to aLast in the text export format of the model, one line each ending with CR LF, for a Copy lines command. The application puts the text on the clipboard.

```pascal
function RowsToText(aFirst, aLast: Integer): string;
```

```cpp
UnicodeString __fastcall RowsToText(int aFirst, int aLast);
```

### ResolveColor

Colors, else the colour of the grid theme.

```pascal
function ResolveColor(aEntry: TsgcGridLogColorEntry): TsgcUIColor;
```

```cpp
TsgcUIColor __fastcall ResolveColor(TsgcGridLogColorEntry aEntry);
```

