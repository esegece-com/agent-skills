# TsgcWinFormsRating

namespace: esegece.sgcEditors
assembly: esegece.sgcEditors.WinForms
host: WinForms
delphi: TsgcVCLRating, TsgcFMXRating (unit sgcEditors_VCL_Value)

Add `using esegece.sgcEditors;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `uint AccentColor { get; set; }` | `uint` |
| `bool AllowClear { get; set; }` | `bool` |
| `int Count { get; set; }` | `int` |
| `string DataField { get; set; }` | `string` |
| `string DataMember { get; set; }` | `string` |
| `object DataSource { get; set; }` | `object` |
| `bool DroppedDown { get; set; }` | `bool` |
| `uint EmptyColor { get; set; }` | `uint` |
| `uint FillColor { get; set; }` | `uint` |
| `TsgcEditorFormatSettings FormatSettings { get; set; }` | [TsgcEditorFormatSettings](../types/TsgcEditorFormatSettings.md) |
| `uint FrameCount { get; }` | `uint` |
| `TsgcEditorRatingGlyph Glyph { get; set; }` | [TsgcEditorRatingGlyph](../types/TsgcEditorRatingGlyph.md) |
| `double GlyphSize { get; set; }` | `double` |
| `TsgcWinFormsEditorInnerEdit InnerEdit { get; }` | `TsgcWinFormsEditorInnerEdit` |
| `int MaxFPS { get; set; }` | `int` |
| `TsgcEditorModel Model { get; }` | [TsgcEditorModel](../types/TsgcEditorModel.md) |
| `TsgcUINotifyEvent OnChange { get; set; }` | [TsgcUINotifyEvent](../types/TsgcUINotifyEvent.md) |
| `TsgcRatingDrawGlyphEvent OnDrawGlyph { get; set; }` | [TsgcRatingDrawGlyphEvent](../types/TsgcRatingDrawGlyphEvent.md) |
| `TsgcRatingHoverEvent OnHover { get; set; }` | [TsgcRatingHoverEvent](../types/TsgcRatingHoverEvent.md) |
| `uint OverlayFrameCount { get; }` | `uint` |
| `TsgcWinFormsEditorPopup Popup { get; }` | `TsgcWinFormsEditorPopup` |
| `TsgcEditorRatingPrecision Precision { get; set; }` | [TsgcEditorRatingPrecision](../types/TsgcEditorRatingPrecision.md) |
| `TsgcRatingModel RatingModel { get; }` | [TsgcRatingModel](../types/TsgcRatingModel.md) |
| `bool ReadOnly { get; set; }` | `bool` |
| `TsgcUISmartPasteFieldType SmartPasteFieldType { get; }` | [TsgcUISmartPasteFieldType](../types/TsgcUISmartPasteFieldType.md) |
| `double Spacing { get; set; }` | `double` |
| `TsgcUITextStyle TextStyle { get; set; }` | [TsgcUITextStyle](../types/TsgcUITextStyle.md) |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](../types/TsgcUITheme.md) |
| `double Value { get; set; }` | `double` |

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
| `void SmartPasteAllowedValues(IList<string> aList)` | `void` |
| `string SmartPasteGetValue()` | `string` |
| `bool SmartPasteSetValue(string aValue)` | `bool` |
| `bool ValidationCheck(out string aMessage)` | `bool` |
| `string ValidationGetValue()` | `string` |
| `void ValidationSetState(string aMessage, bool aRequired)` | `void` |

