# TsgcGridLogLink

namespace: esegece.sgcGrid
assembly: esegece.sgcGrid
host: none (model, shared by every host)
delphi: TsgcGridLogLink (unit sgcGrid_LogLink)

Add `using esegece.sgcGrid;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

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

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `bool Active { get; set; }` | `bool` | Starts showing the model. The link attaches at run time only, so a .dfm or .fmx never streams its columns or rules. False restores the virtual mode and the OnGetValue of the data, and removes the columns and rules the link created. Default False. |
| `TsgcGridLogColors Colors { get; set; }` | [TsgcGridLogColors](../types/TsgcGridLogColors.md) | Trace, Debug, Info, Warning, Error, Fatal and FatalBack, ARGB values. 0 (the default) takes the colour of the grid theme, see below. |
| `TsgcGridLogColumns Columns { get; set; }` | [TsgcGridLogColumns](../types/TsgcGridLogColumns.md) | The visible columns: glcSeq, glcTime, glcLevel, glcSource, glcMessage and glcProperties. The default is time, level, source and message; the others stay in the column chooser. |
| `bool CreateColumns { get; set; }` | `bool` | True (the default) adds the six log columns that the grid does not have yet, with the field names Seq, Time, Level, Source, Message and Properties. False keeps the columns of the application, and the link fills only the fields that exist. The hidden helper columns LevelCode and Highlight are always added for the rules. |
| `bool FollowTail { get; set; }` | `bool` | True (the default) switches on the TailMode of the grid: the last line stays visible while the grid is at the end. Resume and ScrollToEnd scroll to the end. While the grid is scrolled up or paused, the visible lines stay in place between change notices. A line the ring drops before the next notice shows as an empty row until then, and RowEntry returns False for it. |
| `object Grid { get; set; }` | `object` | The grid: a TsgcVCLGrid, a TsgcFMXGrid or any component with grid data (IsgcGridDataHost or a Data property). The rules go into its published FormatRules. |
| `TsgcGridLogHighlights Highlights { get; set; }` | [TsgcGridLogHighlights](../types/TsgcGridLogHighlights.md) | The highlighting rules, see below. |
| `TsgcGridLogModel Model { get; set; }` | `TsgcGridLogModel` | The log to show. |
| `TsgcUINotifyEvent OnFollowChange { get; set; }` | [TsgcUINotifyEvent](../types/TsgcUINotifyEvent.md) | Following changed: the user scrolled up or back to the end, or Pause, Resume or ScrollToEnd ran. For example to enable a Follow button. |
| `bool Paused { get; set; }` | `bool` | Public, run time only. Setting it calls Pause or Resume. |
| `bool RowColors { get; set; }` | `bool` | True (the default) adds the six level rules. |
| `string TimeFormat { get; set; }` | `string` | The display format of the Time column. Empty uses hh:nn:ss.zzz. |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `bool Following()` | `bool` | True when FollowTail is True, the link is not paused and the last line of the grid is visible. |
| `void Pause()` | `void` | Holds the number of lines shown. The new lines are counted in PendingCount. |
| `int PendingCount()` | `int` | The lines of the view that arrived while paused, 0 when not paused. |
| `void Refresh()` | `void` | Rebuilds the columns, the rules and the number of lines shown. |
| `uint ResolveColor(TsgcGridLogColorEntry aEntry)` | `uint` | Colors, else the colour of the grid theme. |
| `void Resume()` | `void` | Shows the pending lines and, with FollowTail, scrolls to the end. |
| `bool RowEntry(int aRow, out TsgcGridLogEntry aEntry)` | `bool` | The TsgcGridLogEntry of a grid row, for a details pane. False when the row has no line. |
| `string RowsToText(int aFirst, int aLast)` | `string` | The grid rows aFirst to aLast in the text export format of the model, one line each ending with CR LF, for a Copy lines command. The application puts the text on the clipboard. |
| `void ScrollToEnd()` | `void` | Scrolls to the last line, so the grid follows the tail again. |

