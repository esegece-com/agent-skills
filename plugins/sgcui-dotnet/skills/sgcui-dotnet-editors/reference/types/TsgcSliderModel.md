# TsgcSliderModel

namespace: esegece.sgcEditors
assembly: esegece.sgcEditors

## Properties

| Property | Type |
| --- | --- |
| `uint AccentColor { get; set; }` | `uint` |
| `int ActiveThumb { get; set; }` | `int` |
| `int DragThumb { get; }` | `int` |
| `bool Enabled { get; set; }` | `bool` |
| `double EndValue { get; set; }` | `double` |
| `string ErrorText { get; set; }` | `string` |
| `bool Focused { get; set; }` | `bool` |
| `TsgcEditorFormatSettings FormatSettings { get; set; }` | [TsgcEditorFormatSettings](TsgcEditorFormatSettings.md) |
| `int HotPart { get; set; }` | `int` |
| `string LabelFormat { get; set; }` | `string` |
| `TsgcSliderLabels Labels { get; }` | [TsgcSliderLabels](TsgcSliderLabels.md) |
| `double LargeStep { get; set; }` | `double` |
| `double Max { get; set; }` | `double` |
| `double Min { get; set; }` | `double` |
| `double MinRange { get; set; }` | `double` |
| `TsgcUINotifyEvent OnChangeComplete { get; set; }` | [TsgcUINotifyEvent](TsgcUINotifyEvent.md) |
| `TsgcSliderFormatLabelEvent OnFormatLabel { get; set; }` | [TsgcSliderFormatLabelEvent](TsgcSliderFormatLabelEvent.md) |
| `TsgcEditorMeasureEvent OnMeasure { get; set; }` | [TsgcEditorMeasureEvent](TsgcEditorMeasureEvent.md) |
| `TsgcEditorModelChangeEvent OnModelChange { get; set; }` | [TsgcEditorModelChangeEvent](TsgcEditorModelChangeEvent.md) |
| `TsgcEditorOrientation Orientation { get; set; }` | [TsgcEditorOrientation](TsgcEditorOrientation.md) |
| `TsgcEditorsPainter Painter { get; }` | [TsgcEditorsPainter](TsgcEditorsPainter.md) |
| `bool RangeMode { get; set; }` | `bool` |
| `bool ReadOnly { get; set; }` | `bool` |
| `bool Required { get; set; }` | `bool` |
| `bool ShowLabels { get; set; }` | `bool` |
| `bool ShowValueTip { get; set; }` | `bool` |
| `double Step { get; set; }` | `double` |
| `TsgcUITextStyle TextStyle { get; set; }` | [TsgcUITextStyle](TsgcUITextStyle.md) |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](TsgcUITheme.md) |
| `double TickInterval { get; set; }` | `double` |
| `TsgcEditorTickPlacement TickPlacement { get; set; }` | [TsgcEditorTickPlacement](TsgcEditorTickPlacement.md) |
| `double Value { get; set; }` | `double` |
| `double ViewHeight { get; }` | `double` |
| `double ViewWidth { get; }` | `double` |

## Methods

| Method | Returns |
| --- | --- |
| `void Assign(object Source)` | `void` |
| `void BeginUpdate()` | `void` |
| `bool Dragging()` | `bool` |
| `void EndUpdate()` | `void` |
| `string FormatValue(double aValue)` | `string` |
| `int HitTest(double aX, double aY)` | `int` |
| `bool IsInvalid()` | `bool` |
| `bool IsRange()` | `bool` |
| `bool IsUpdating()` | `bool` |
| `bool KeyDown(ref ushort aKey, TsgcEditorShiftState aShift)` | `bool` |
| `bool KeyPress(ref char aKey)` | `bool` |
| `bool KeyUp(ref ushort aKey, TsgcEditorShiftState aShift)` | `bool` |
| `int LabelCount()` | `int` |
| `double MeasureText(string aText, TsgcUIFontStyle aFont)` | `double` |
| `bool MouseDown(TsgcEditorMouseButton aButton, TsgcEditorShiftState aShift, double aX, double aY)` | `bool` |
| `bool MouseLeave()` | `bool` |
| `bool MouseMove(TsgcEditorShiftState aShift, double aX, double aY)` | `bool` |
| `bool MouseUp(TsgcEditorMouseButton aButton, TsgcEditorShiftState aShift, double aX, double aY)` | `bool` |
| `bool MouseWheel(TsgcEditorShiftState aShift, int aWheelDelta, double aX, double aY)` | `bool` |
| `double PageStep()` | `double` |
| `double PosToValue(double aPos)` | `double` |
| `void Render(TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale)` | `void` |
| `void RenderOverlay(TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale)` | `void` |
| `void SaveToSVG(Stream aStream, int aWidth, int aHeight, double aScale)` | `void` |
| `void SaveToSVG(string aFileName, int aWidth, int aHeight, double aScale)` | `void` |
| `void SetViewSize(double aWidth, double aHeight)` | `void` |
| `double SmallStep()` | `double` |
| `void ThumbCenter(int aThumb, out double aX, out double aY)` | `void` |
| `double ThumbValue(int aThumb)` | `double` |
| `double ValueToPos(double aValue)` | `double` |
| `bool WantsTab(TsgcEditorShiftState aShift)` | `bool` |

