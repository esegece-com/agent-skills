# TsgcCommandPaletteModel

namespace: esegece.sgcNavigation
assembly: esegece.sgcNavigation

## Overview

**Unit:** sgcNavigation_Palette

**TsgcCommandPaletteModel** is the framework neutral command palette: the own commands, the sources, the recently used list, the query and the scored results. **TsgcCommandPaletteController** in the same unit maps the keys and the mouse to the model. The VCL, FireMonkey, WinForms, WPF and Avalonia palettes own one model each. The whole unit is part of the Registered edition (SGC_NAVIGATION_ADVANCED). The model is used from the main thread.

### Results

**Refresh** calls UpdateCommands of every source and builds the results:

- An empty Query lists the "Recently used" section, the ids of Recent that still exist, most recent first, and then every other command grouped by category. The categories keep the order in which they first appear: the own commands first, then the sources in collection order.
- A Query ranks the commands with sgcFuzzyMatch over the Caption. When the caption does not match, Keywords, Category and Path are tried with a quarter of the score and no highlight. The list is sorted by score, then by caption.
- OnFilter can change the score of every command or hide it.
- Hidden commands are never listed, disabled ones only with ShowDisabled.
- Section headers (ShowCategory) are rows that cannot be selected.
- MaxResults (100 by default) caps the number of command rows.

### Controller

**TsgcCommandPaletteController**.Create(aModel, aHost) takes an IsgcCommandPaletteHost (Invalidate, Close, NotifyAcc). QueryChanged(aQuery) sets the query. KeyDown(aKey, aShift) moves the selection with Up and Down (wrapping), PgUp, PgDn, Home and End, executes the selected command with Enter and asks the host to close with Enter and Escape. MouseMove, MouseDown, MouseUp and MouseWheel handle the pointer.

### Example

```csharp
using System;
using esegece.sgcNavigation;

internal static class Program
{
    private static void Main()
    {
        TsgcCommandPaletteModel oModel = new TsgcCommandPaletteModel();
        oModel.Commands.AddCommand("Open file", "File", "Ctrl+O");
        oModel.Commands.AddCommand("Save all", "File", "Ctrl+Shift+S");
        oModel.Commands.AddCommand("Toggle sidebar", "View");
        oModel.Query = "sv";
        for (int i = 0; i < oModel.ResultCount; i++)
            if (oModel.Results(i).Kind == TsgcCommandPaletteResultKind.cprCommand)
                Console.WriteLine(oModel.Results(i).Caption + " " + oModel.Results(i).Score);
    }
}
```

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `uint AccentColor { get; set; }` | `uint` | Published, see TsgcVCLCommandPalette. |
| `int CommandCount { get; }` | `int` | The rows, headers included, and the number of command rows. A TsgcCommandPaletteResult has Kind (cprCommand or cprHeader), Caption, Info (the TsgcUICommandInfo), ImageIndex, SourceIndex (-1 for an own command), CommandIndex, Score and MatchPositions. |
| `TsgcCommandPaletteCommands Commands { get; set; }` | [TsgcCommandPaletteCommands](TsgcCommandPaletteCommands.md) | Published, see TsgcVCLCommandPalette. |
| `int HotIndex { get; }` | `int` | The selected row (never a header), the first row shown and the row under the pointer. |
| `int ItemIndex { get; set; }` | `int` | The selected row (never a header), the first row shown and the row under the pointer. |
| `int LayoutHeight { get; }` | `int` | |
| `double LayoutScale { get; }` | `double` | |
| `int LayoutWidth { get; }` | `int` | |
| `int MaxRecent { get; set; }` | `int` | Published, see TsgcVCLCommandPalette. |
| `int MaxResults { get; set; }` | `int` | The maximum number of command rows, 100 by default. |
| `TsgcUINotifyEvent OnChange { get; set; }` | [TsgcUINotifyEvent](TsgcUINotifyEvent.md) | |
| `TsgcUINotifyEvent OnClose { get; set; }` | [TsgcUINotifyEvent](TsgcUINotifyEvent.md) | |
| `TsgcCommandPaletteExecuteEvent OnExecute { get; set; }` | [TsgcCommandPaletteExecuteEvent](TsgcCommandPaletteExecuteEvent.md) | |
| `TsgcCommandPaletteFilterEvent OnFilter { get; set; }` | [TsgcCommandPaletteFilterEvent](TsgcCommandPaletteFilterEvent.md) | |
| `TsgcUINotifyEvent OnShow { get; set; }` | [TsgcUINotifyEvent](TsgcUINotifyEvent.md) | |
| `object Owner { get; }` | `object` | |
| `string Placeholder { get; set; }` | `string` | Published, see TsgcVCLCommandPalette. |
| `string Query { get; set; }` | `string` | The text typed by the user. Setting it calls Refresh. |
| `List<string> Recent { get; set; }` | `List<string>` | Published, see TsgcVCLCommandPalette. |
| `int ResultCount { get; }` | `int` | The rows, headers included, and the number of command rows. A TsgcCommandPaletteResult has Kind (cprCommand or cprHeader), Caption, Info (the TsgcUICommandInfo), ImageIndex, SourceIndex (-1 for an own command), CommandIndex, Score and MatchPositions. |
| `bool ShowCategory { get; set; }` | `bool` | Published, see TsgcVCLCommandPalette. |
| `bool ShowDisabled { get; set; }` | `bool` | Published, see TsgcVCLCommandPalette. |
| `bool ShowIcons { get; set; }` | `bool` | Published, see TsgcVCLCommandPalette. |
| `TsgcCommandPaletteSources Sources { get; set; }` | [TsgcCommandPaletteSources](TsgcCommandPaletteSources.md) | Published, see TsgcVCLCommandPalette. |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](TsgcUITheme.md) | Published, see TsgcVCLCommandPalette. |
| `int TopIndex { get; set; }` | `int` | The selected row (never a header), the first row shown and the row under the pointer. |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `void AddRecent(string aId)` | `void` | Moves an id to the front of Recent, keeping at most MaxRecent ids. |
| `void Assign(object Source)` | `void` | |
| `void DoClose()` | `void` | |
| `void DoShow()` | `void` | |
| `bool EnsureVisible(int aIndex)` | `bool` | Keyboard navigation over the command rows and scrolling. |
| `bool Execute(int aResultIndex)` | `bool` | Runs a command: the own OnExecute, else its Action (Command in .NET), else the ExecuteCommand of the source. Then records the Id in Recent and fires OnExecute. False when the row is not an enabled command or the source refused. |
| `int FirstSelectable()` | `int` | Keyboard navigation over the command rows and scrolling. |
| `uint GetAccent()` | `uint` | |
| `bool GetSourceImage(int aResultIndex, out TsgcUIARGBBuffer aImage)` | `bool` | |
| `int HitTest(double aX, double aY)` | `int` | The rows of a list in device pixels from TopIndex, and the row under a point. |
| `bool IsSelectable(int aIndex)` | `bool` | |
| `int LastSelectable()` | `int` | Keyboard navigation over the command rows and scrolling. |
| `void Layout(int aWidth, int aHeight, double aScale, TsgcUICanvas aCanvas)` | `void` | The rows of a list in device pixels from TopIndex, and the row under a point. |
| `bool LoadRecent(string aJSON)` | `bool` | Recent as JSON: an object with the array "recent" of the ids. |
| `int MaxTopIndex()` | `int` | |
| `int NextSelectable(int aIndex)` | `int` | Keyboard navigation over the command rows and scrolling. |
| `int PageRows()` | `int` | Keyboard navigation over the command rows and scrolling. |
| `int PrevSelectable(int aIndex)` | `int` | Keyboard navigation over the command rows and scrolling. |
| `void Refresh()` | `void` | Rebuilds the results. ItemIndex goes to the first command and TopIndex to 0. |
| `TsgcCommandPaletteResult Results(int Index)` | [TsgcCommandPaletteResult](TsgcCommandPaletteResult.md) | The rows, headers included, and the number of command rows. A TsgcCommandPaletteResult has Kind (cprCommand or cprHeader), Caption, Info (the TsgcUICommandInfo), ImageIndex, SourceIndex (-1 for an own command), CommandIndex, Score and MatchPositions. |
| `double RowHeight(int aIndex, double aScale)` | `double` | |
| `string SaveRecent()` | `string` | Recent as JSON: an object with the array "recent" of the ids. |
| `bool ScrollBy(int aRows)` | `bool` | Keyboard navigation over the command rows and scrolling. |
| `void SetHot(int aIndex)` | `void` | |

