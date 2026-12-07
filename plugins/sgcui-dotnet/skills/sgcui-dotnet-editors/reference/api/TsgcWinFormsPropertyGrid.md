# TsgcWinFormsPropertyGrid

namespace: esegece.sgcEditors
assembly: esegece.sgcEditors.WinForms
host: WinForms
delphi: TsgcVCLPropertyGrid, TsgcFMXPropertyGrid (unit sgcEditors_VCL_PropertyGrid)

Add `using esegece.sgcEditors;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `uint AccentColor { get; set; }` | `uint` |
| `TsgcPropertyGridBooleanStyle BooleanStyle { get; set; }` | [TsgcPropertyGridBooleanStyle](../types/TsgcPropertyGridBooleanStyle.md) |
| `int DescriptionHeight { get; set; }` | `int` |
| `bool DroppedDown { get; set; }` | `bool` |
| `Control Editor { get; }` | `Control` |
| `string FilterText { get; set; }` | `string` |
| `TsgcEditorFormatSettings FormatSettings { get; set; }` | [TsgcEditorFormatSettings](../types/TsgcEditorFormatSettings.md) |
| `uint FrameCount { get; }` | `uint` |
| `TsgcPropertyGridModel GridModel { get; }` | [TsgcPropertyGridModel](../types/TsgcPropertyGridModel.md) |
| `TsgcWinFormsEditorInnerEdit InnerEdit { get; }` | `TsgcWinFormsEditorInnerEdit` |
| `TsgcPropertyGridInspector Inspector { get; }` | [TsgcPropertyGridInspector](../types/TsgcPropertyGridInspector.md) |
| `int MaxDepth { get; set; }` | `int` |
| `int MaxFPS { get; set; }` | `int` |
| `TsgcEditorModel Model { get; }` | [TsgcEditorModel](../types/TsgcEditorModel.md) |
| `TsgcUINotifyEvent OnChange { get; set; }` | [TsgcUINotifyEvent](../types/TsgcUINotifyEvent.md) |
| `uint OverlayFrameCount { get; }` | `uint` |
| `TsgcWinFormsEditorPopup Popup { get; }` | `TsgcWinFormsEditorPopup` |
| `bool ReadOnly { get; set; }` | `bool` |
| `int RowHeight { get; set; }` | `int` |
| `TsgcWinFormsSearchEdit SearchEdit { get; }` | `TsgcWinFormsSearchEdit` |
| `object SelectedObject { get; set; }` | `object` |
| `object[] SelectedObjects { get; set; }` | `object[]` |
| `TsgcPropertyGridRow SelectedRow { get; set; }` | [TsgcPropertyGridRow](../types/TsgcPropertyGridRow.md) |
| `bool ShowDescription { get; set; }` | `bool` |
| `bool ShowSearch { get; set; }` | `bool` |
| `bool ShowToolbar { get; set; }` | `bool` |
| `int SplitterPosition { get; set; }` | `int` |
| `TsgcUITextStyle TextStyle { get; set; }` | [TsgcUITextStyle](../types/TsgcUITextStyle.md) |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](../types/TsgcUITheme.md) |
| `TsgcPropertyGridView View { get; set; }` | [TsgcPropertyGridView](../types/TsgcPropertyGridView.md) |

## Events

| Event | Handler |
| --- | --- |
| `EditorButtonClick` | `EventHandler<TsgcPropertyGridEditorButtonEventArgs>` |
| `FilterProperty` | `EventHandler<TsgcPropertyGridFilterEventArgs>` |
| `GetCategory` | `EventHandler<TsgcPropertyGridCategoryEventArgs>` |
| `GetCustomRows` | `EventHandler<TsgcPropertyGridCustomRowsEventArgs>` |
| `GetDescription` | `EventHandler<TsgcPropertyGridDescriptionEventArgs>` |
| `PropertyChanged` | `PropertyChangedEventHandler` |
| `PropertyValueChanged` | `EventHandler<TsgcPropertyGridValueChangedEventArgs>` |
| `PropertyValueChanging` | `EventHandler<TsgcPropertyGridValueChangingEventArgs>` |

## Methods

| Method | Returns |
| --- | --- |
| `Point ClientToLogical(Point aPoint)` | `Point` |
| `void CloseUp(bool aAccept)` | `void` |
| `void CollapseAll()` | `void` |
| `void ContentChanged()` | `void` |
| `void DropDown()` | `void` |
| `bool EditSelected()` | `bool` |
| `void ExpandAll()` | `void` |
| `TsgcPropertyGridRow FindRow(string aPath)` | [TsgcPropertyGridRow](../types/TsgcPropertyGridRow.md) |
| `TsgcUIAccElement GetAccRoot()` | [TsgcUIAccElement](../types/TsgcUIAccElement.md) |
| `double GetScale()` | `double` |
| `object GetValue(string aPath)` | `object` |
| `int LogicalHeight()` | `int` |
| `Rectangle LogicalToClient(Rectangle aRect)` | `Rectangle` |
| `int LogicalWidth()` | `int` |
| `void OverlayChanged()` | `void` |
| `void Rebuild()` | `void` |
| `void Refresh()` | `void` |
| `bool RenderPrint(TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale)` | `bool` |
| `void SaveToPNG(Stream aStream, double aScale)` | `void` |
| `void SaveToPNG(string aFileName, double aScale)` | `void` |
| `void SaveToSVG(Stream aStream, double aScale)` | `void` |
| `void SaveToSVG(string aFileName, double aScale)` | `void` |
| `bool SetValue(string aPath, object aValue)` | `bool` |
| `bool SetValueText(string aPath, string aText)` | `bool` |
| `bool ValidationCheck(out string aMessage)` | `bool` |
| `string ValidationGetValue()` | `string` |
| `void ValidationSetState(string aMessage, bool aRequired)` | `void` |

