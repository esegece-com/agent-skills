# TsgcWinFormsCheckGroup

namespace: esegece.sgcEditors
assembly: esegece.sgcEditors.WinForms
host: WinForms
delphi: TsgcVCLCheckGroup, TsgcFMXCheckGroup (unit sgcEditors_VCL_CheckGroup)

Add `using esegece.sgcEditors;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `uint AccentColor { get; set; }` | `uint` |
| `string Caption { get; set; }` | `string` |
| `TsgcCheckGroupModel CheckGroupModel { get; }` | [TsgcCheckGroupModel](../types/TsgcCheckGroupModel.md) |
| `int CheckedCount { get; }` | `int` |
| `int Columns { get; set; }` | `int` |
| `string DataField { get; set; }` | `string` |
| `string DataMember { get; set; }` | `string` |
| `object DataSource { get; set; }` | `object` |
| `char Delimiter { get; set; }` | `char` |
| `bool DroppedDown { get; set; }` | `bool` |
| `TsgcEditorFormatSettings FormatSettings { get; set; }` | [TsgcEditorFormatSettings](../types/TsgcEditorFormatSettings.md) |
| `uint FrameCount { get; }` | `uint` |
| `ImageList Images { get; set; }` | `ImageList` |
| `TsgcWinFormsEditorInnerEdit InnerEdit { get; }` | `TsgcWinFormsEditorInnerEdit` |
| `TsgcCheckGroupItems Items { get; set; }` | [TsgcCheckGroupItems](../types/TsgcCheckGroupItems.md) |
| `int MaxFPS { get; set; }` | `int` |
| `TsgcEditorModel Model { get; }` | [TsgcEditorModel](../types/TsgcEditorModel.md) |
| `TsgcUINotifyEvent OnChange { get; set; }` | [TsgcUINotifyEvent](../types/TsgcUINotifyEvent.md) |
| `uint OverlayFrameCount { get; }` | `uint` |
| `TsgcWinFormsEditorPopup Popup { get; }` | `TsgcWinFormsEditorPopup` |
| `bool ReadOnly { get; set; }` | `bool` |
| `bool ShowCheckAll { get; set; }` | `bool` |
| `TsgcUISmartPasteFieldType SmartPasteFieldType { get; }` | [TsgcUISmartPasteFieldType](../types/TsgcUISmartPasteFieldType.md) |
| `TsgcUITextStyle TextStyle { get; set; }` | [TsgcUITextStyle](../types/TsgcUITextStyle.md) |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](../types/TsgcUITheme.md) |
| `string Value { get; set; }` | `string` |
| `TsgcCheckGroupValueFormat ValueFormat { get; set; }` | [TsgcCheckGroupValueFormat](../types/TsgcCheckGroupValueFormat.md) |

## Events

| Event | Handler |
| --- | --- |
| `PropertyChanged` | `PropertyChangedEventHandler` |

## Methods

| Method | Returns |
| --- | --- |
| `Point ClientToLogical(Point aPoint)` | `Point` |
| `void CloseUp(bool aAccept)` | `void` |
| `void ContentChanged()` | `void` |
| `void DropDown()` | `void` |
| `TsgcUIAccElement GetAccRoot()` | [TsgcUIAccElement](../types/TsgcUIAccElement.md) |
| `bool GetChecked(int aIndex)` | `bool` |
| `double GetScale()` | `double` |
| `int LogicalHeight()` | `int` |
| `Rectangle LogicalToClient(Rectangle aRect)` | `Rectangle` |
| `int LogicalWidth()` | `int` |
| `void OverlayChanged()` | `void` |
| `bool RenderPrint(TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale)` | `bool` |
| `void SaveToPNG(Stream aStream, double aScale)` | `void` |
| `void SaveToPNG(string aFileName, double aScale)` | `void` |
| `void SaveToSVG(Stream aStream, double aScale)` | `void` |
| `void SaveToSVG(string aFileName, double aScale)` | `void` |
| `void SetChecked(int aIndex, bool aValue)` | `void` |
| `void SmartPasteAllowedValues(IList<string> aList)` | `void` |
| `string SmartPasteGetValue()` | `string` |
| `bool SmartPasteSetValue(string aValue)` | `bool` |
| `void Toggle(int aIndex)` | `void` |
| `bool ValidationCheck(out string aMessage)` | `bool` |
| `string ValidationGetValue()` | `string` |
| `void ValidationSetState(string aMessage, bool aRequired)` | `void` |

