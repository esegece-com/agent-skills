# TsgcCommandPaletteModel

namespace: esegece.sgcNavigation
assembly: esegece.sgcNavigation

## Properties

| Property | Type |
| --- | --- |
| `uint AccentColor { get; set; }` | `uint` |
| `int CommandCount { get; }` | `int` |
| `TsgcCommandPaletteCommands Commands { get; set; }` | [TsgcCommandPaletteCommands](TsgcCommandPaletteCommands.md) |
| `int HotIndex { get; }` | `int` |
| `int ItemIndex { get; set; }` | `int` |
| `int LayoutHeight { get; }` | `int` |
| `double LayoutScale { get; }` | `double` |
| `int LayoutWidth { get; }` | `int` |
| `int MaxRecent { get; set; }` | `int` |
| `int MaxResults { get; set; }` | `int` |
| `TsgcUINotifyEvent OnChange { get; set; }` | [TsgcUINotifyEvent](TsgcUINotifyEvent.md) |
| `TsgcUINotifyEvent OnClose { get; set; }` | [TsgcUINotifyEvent](TsgcUINotifyEvent.md) |
| `TsgcCommandPaletteExecuteEvent OnExecute { get; set; }` | [TsgcCommandPaletteExecuteEvent](TsgcCommandPaletteExecuteEvent.md) |
| `TsgcCommandPaletteFilterEvent OnFilter { get; set; }` | [TsgcCommandPaletteFilterEvent](TsgcCommandPaletteFilterEvent.md) |
| `TsgcUINotifyEvent OnShow { get; set; }` | [TsgcUINotifyEvent](TsgcUINotifyEvent.md) |
| `object Owner { get; }` | `object` |
| `string Placeholder { get; set; }` | `string` |
| `string Query { get; set; }` | `string` |
| `List<string> Recent { get; set; }` | `List<string>` |
| `int ResultCount { get; }` | `int` |
| `bool ShowCategory { get; set; }` | `bool` |
| `bool ShowDisabled { get; set; }` | `bool` |
| `bool ShowIcons { get; set; }` | `bool` |
| `TsgcCommandPaletteSources Sources { get; set; }` | [TsgcCommandPaletteSources](TsgcCommandPaletteSources.md) |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](TsgcUITheme.md) |
| `int TopIndex { get; set; }` | `int` |

## Methods

| Method | Returns |
| --- | --- |
| `void AddRecent(string aId)` | `void` |
| `void Assign(object Source)` | `void` |
| `void DoClose()` | `void` |
| `void DoShow()` | `void` |
| `bool EnsureVisible(int aIndex)` | `bool` |
| `bool Execute(int aResultIndex)` | `bool` |
| `int FirstSelectable()` | `int` |
| `uint GetAccent()` | `uint` |
| `bool GetSourceImage(int aResultIndex, out TsgcUIARGBBuffer aImage)` | `bool` |
| `int HitTest(double aX, double aY)` | `int` |
| `bool IsSelectable(int aIndex)` | `bool` |
| `int LastSelectable()` | `int` |
| `void Layout(int aWidth, int aHeight, double aScale, TsgcUICanvas aCanvas)` | `void` |
| `bool LoadRecent(string aJSON)` | `bool` |
| `int MaxTopIndex()` | `int` |
| `int NextSelectable(int aIndex)` | `int` |
| `int PageRows()` | `int` |
| `int PrevSelectable(int aIndex)` | `int` |
| `void Refresh()` | `void` |
| `TsgcCommandPaletteResult Results(int Index)` | [TsgcCommandPaletteResult](TsgcCommandPaletteResult.md) |
| `double RowHeight(int aIndex, double aScale)` | `double` |
| `string SaveRecent()` | `string` |
| `bool ScrollBy(int aRows)` | `bool` |
| `void SetHot(int aIndex)` | `void` |

