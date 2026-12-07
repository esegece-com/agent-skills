# TsgcWpfPropertyGrid

namespace: esegece.sgcEditors
assembly: esegece.sgcEditors.Wpf
host: Wpf
delphi: TsgcVCLPropertyGrid, TsgcFMXPropertyGrid (unit sgcEditors_VCL_PropertyGrid)

Add `using esegece.sgcEditors;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## XAML

Declare the namespace on the root element of the `.xaml` file, then the control:

```xml
xmlns:sgc="https://www.esegece.com/sgcui"

<sgc:TsgcWpfPropertyGrid x:Name="WpfPropertyGrid1" />
```

Properties listed below can be set as XAML attributes when their type has a
text form (numbers, strings, booleans, enums); the others are set in code.

## Bindable properties

Dependency properties, the targets of bindings, styles and animations:

| Field | Property type | Owner |
| --- | --- | --- |
| `FilterTextProperty` | `string` | `TsgcWpfPropertyGrid` |
| `SelectedObjectProperty` | `object` | `TsgcWpfPropertyGrid` |
| `ViewProperty` | `TsgcPropertyGridView` | `TsgcWpfPropertyGrid` |

## Properties

| Property | Type |
| --- | --- |
| `uint AccentColor { get; set; }` | `uint` |
| `TsgcPropertyGridBooleanStyle BooleanStyle { get; set; }` | [TsgcPropertyGridBooleanStyle](../types/TsgcPropertyGridBooleanStyle.md) |
| `int DescriptionHeight { get; set; }` | `int` |
| `bool DroppedDown { get; set; }` | `bool` |
| `TsgcWpfCustomEditor Editor { get; }` | `TsgcWpfCustomEditor` |
| `string FilterText { get; set; }` | `string` |
| `TsgcEditorFormatSettings FormatSettings { get; set; }` | [TsgcEditorFormatSettings](../types/TsgcEditorFormatSettings.md) |
| `uint FrameCount { get; }` | `uint` |
| `TsgcPropertyGridModel GridModel { get; }` | [TsgcPropertyGridModel](../types/TsgcPropertyGridModel.md) |
| `TsgcWpfEditorInnerEdit InnerEdit { get; }` | `TsgcWpfEditorInnerEdit` |
| `Rect InnerEditRect { get; }` | `Rect` |
| `TsgcPropertyGridInspector Inspector { get; }` | [TsgcPropertyGridInspector](../types/TsgcPropertyGridInspector.md) |
| `int MaxDepth { get; set; }` | `int` |
| `int MaxFPS { get; set; }` | `int` |
| `TsgcEditorModel Model { get; }` | [TsgcEditorModel](../types/TsgcEditorModel.md) |
| `TsgcUINotifyEvent OnChange { get; set; }` | [TsgcUINotifyEvent](../types/TsgcUINotifyEvent.md) |
| `uint OverlayFrameCount { get; }` | `uint` |
| `TsgcWpfEditorPopup Popup { get; }` | `TsgcWpfEditorPopup` |
| `bool ReadOnly { get; set; }` | `bool` |
| `int RowHeight { get; set; }` | `int` |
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
| `Rect LogicalToClient(Rect aRect)` | `Rect` |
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
| `bool ValidationCheck(out string aMessage)` | `bool` |
| `string ValidationGetValue()` | `string` |
| `void ValidationSetState(string aMessage, bool aRequired)` | `void` |

