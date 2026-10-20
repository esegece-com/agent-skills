# TsgcAvaloniaLookupEdit

namespace: esegece.sgcEditors
assembly: esegece.sgcEditors.Avalonia
host: Avalonia
delphi: TsgcVCLLookupEdit, TsgcFMXLookupEdit (unit sgcEditors_VCL_Lookup)

Add `using esegece.sgcEditors;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## XAML

Declare the namespace on the root element of the `.axaml` file, then the control:

```xml
xmlns:sgc="https://www.esegece.com/sgcui"

<sgc:TsgcAvaloniaLookupEdit x:Name="AvaloniaLookupEdit1" />
```

Properties listed below can be set as XAML attributes when their type has a
text form (numbers, strings, booleans, enums); the others are set in code.

## Bindable properties

Avalonia properties, the targets of bindings, styles and animations:

| Field | Property type | Owner |
| --- | --- | --- |
| `DisplayMemberProperty` | `string` | `TsgcAvaloniaCustomLookupEdit` |
| `ItemsSourceProperty` | `object` | `TsgcAvaloniaCustomLookupEdit` |
| `KeyValueProperty` | `string` | `TsgcAvaloniaCustomLookupEdit` |
| `SelectedItemProperty` | `object` | `TsgcAvaloniaCustomLookupEdit` |
| `SelectedValueProperty` | `object` | `TsgcAvaloniaCustomLookupEdit` |
| `TextProperty` | `string` | `TsgcAvaloniaCustomButtonEdit` |
| `ValueMemberProperty` | `string` | `TsgcAvaloniaCustomLookupEdit` |

## Properties

| Property | Type |
| --- | --- |
| `uint AccentColor { get; set; }` | `uint` |
| `TsgcButtonEditModel ButtonModel { get; }` | [TsgcButtonEditModel](../types/TsgcButtonEditModel.md) |
| `TsgcEditorButtons Buttons { get; set; }` | [TsgcEditorButtons](../types/TsgcEditorButtons.md) |
| `bool CaseSensitive { get; set; }` | `bool` |
| `char ColumnDelimiter { get; set; }` | `char` |
| `TsgcLookupColumns Columns { get; set; }` | [TsgcLookupColumns](../types/TsgcLookupColumns.md) |
| `int DisplayColumn { get; set; }` | `int` |
| `string DisplayMember { get; set; }` | `string` |
| `int DropDownRows { get; set; }` | `int` |
| `int DropDownWidth { get; set; }` | `int` |
| `bool DroppedDown { get; set; }` | `bool` |
| `TsgcEditorFormatSettings FormatSettings { get; set; }` | [TsgcEditorFormatSettings](../types/TsgcEditorFormatSettings.md) |
| `uint FrameCount { get; }` | `uint` |
| `TsgcAvaloniaEditorInnerEdit InnerEdit { get; }` | `TsgcAvaloniaEditorInnerEdit` |
| `int ItemIndex { get; set; }` | `int` |
| `TsgcEditorStrings Items { get; set; }` | [TsgcEditorStrings](../types/TsgcEditorStrings.md) |
| `object ItemsSource { get; set; }` | `object` |
| `int KeyColumn { get; set; }` | `int` |
| `string KeyValue { get; set; }` | `string` |
| `TsgcLookupEditModel LookupModel { get; }` | [TsgcLookupEditModel](../types/TsgcLookupEditModel.md) |
| `TsgcEditorMatchMode MatchMode { get; set; }` | [TsgcEditorMatchMode](../types/TsgcEditorMatchMode.md) |
| `int MaxFPS { get; set; }` | `int` |
| `TsgcEditorModel Model { get; }` | [TsgcEditorModel](../types/TsgcEditorModel.md) |
| `TsgcEditorButtonClickEvent OnButtonClick { get; set; }` | [TsgcEditorButtonClickEvent](../types/TsgcEditorButtonClickEvent.md) |
| `TsgcUINotifyEvent OnChange { get; set; }` | [TsgcUINotifyEvent](../types/TsgcUINotifyEvent.md) |
| `TsgcUINotifyEvent OnCloseUp { get; set; }` | [TsgcUINotifyEvent](../types/TsgcUINotifyEvent.md) |
| `TsgcEditorDrawButtonEvent OnDrawButton { get; set; }` | [TsgcEditorDrawButtonEvent](../types/TsgcEditorDrawButtonEvent.md) |
| `TsgcUINotifyEvent OnDropDown { get; set; }` | [TsgcUINotifyEvent](../types/TsgcUINotifyEvent.md) |
| `TsgcEditorLookupGetItemsEvent OnGetItems { get; set; }` | [TsgcEditorLookupGetItemsEvent](../types/TsgcEditorLookupGetItemsEvent.md) |
| `TsgcEditorLookupNotInListEvent OnNotInList { get; set; }` | [TsgcEditorLookupNotInListEvent](../types/TsgcEditorLookupNotInListEvent.md) |
| `uint OverlayFrameCount { get; }` | `uint` |
| `TsgcAvaloniaEditorPopup Popup { get; }` | `TsgcAvaloniaEditorPopup` |
| `bool ReadOnly { get; set; }` | `bool` |
| `object SelectedItem { get; set; }` | `object` |
| `object SelectedValue { get; set; }` | `object` |
| `bool ShowHeader { get; set; }` | `bool` |
| `TsgcUISmartPasteFieldType SmartPasteFieldType { get; }` | [TsgcUISmartPasteFieldType](../types/TsgcUISmartPasteFieldType.md) |
| `string Text { get; set; }` | `string` |
| `string TextHint { get; set; }` | `string` |
| `TsgcUITextStyle TextStyle { get; set; }` | [TsgcUITextStyle](../types/TsgcUITextStyle.md) |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](../types/TsgcUITheme.md) |
| `string ValueMember { get; set; }` | `string` |

## Methods

| Method | Returns |
| --- | --- |
| `Point ClientToLogical(Point aPoint)` | `Point` |
| `void CloseUp(bool aAccept)` | `void` |
| `void ContentChanged()` | `void` |
| `void DropDown()` | `void` |
| `TsgcUIAccElement GetAccRoot()` | [TsgcUIAccElement](../types/TsgcUIAccElement.md) |
| `double GetScale()` | `double` |
| `bool HitTest(Point point)` | `bool` |
| `int LogicalHeight()` | `int` |
| `Rect LogicalToClient(Rect aRect)` | `Rect` |
| `int LogicalWidth()` | `int` |
| `void OverlayChanged()` | `void` |
| `void Render(DrawingContext context)` | `void` |
| `bool RenderPrint(TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale)` | `bool` |
| `void SaveToPNG(Stream aStream, double aScale)` | `void` |
| `void SaveToPNG(string aFileName, double aScale)` | `void` |
| `void SaveToSVG(Stream aStream, double aScale)` | `void` |
| `void SaveToSVG(string aFileName, double aScale)` | `void` |
| `void SmartPasteAllowedValues(IList<string> aList)` | `void` |
| `string SmartPasteGetValue()` | `string` |
| `bool SmartPasteSetValue(string aValue)` | `bool` |
| `bool ValidationCheck(out string aMessage)` | `bool` |
| `string ValidationGetValue()` | `string` |
| `void ValidationSetState(string aMessage, bool aRequired)` | `void` |

