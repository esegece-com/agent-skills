# TsgcEditorModel

namespace: esegece.sgcEditors
assembly: esegece.sgcEditors

## Overview

**Unit:** sgcEditors_Types

**TsgcEditorModel** is the base class of every model of sgcEditors. It is a TPersistent that uses only the RTL and sgcUICore, so it works with VCL, with FireMonkey and without any window, on Windows and on Linux64. A model holds the value and the options, takes the keys and the mouse, and draws itself in two layers: Render draws the content layer and RenderOverlay the hover, the focus ring and the dragged parts. Every VCL and FireMonkey control hosts one model, public as Model and as a typed property.

| Model | Unit | Used by | Property of the control |
| --- | --- | --- | --- |
| TsgcCalendarModel | sgcEditors_Calendar | The month calendar and the drop-down of the date pickers. | CalendarModel, DropDownCalendar |
| TsgcDatePickerModel | sgcEditors_Picker | The date, time and date and time pickers. | PickerModel |
| TsgcDateTimeDropDownModel | sgcEditors_Picker | The drop-down of the date and time picker: a calendar and a time list side by side. |  |
| TsgcEditorListModel | sgcEditors_List | The time list and the auto-complete list of the token edit. | DropDownTimeList, TokenModel.AutoCompleteList |
| TsgcSliderModel | sgcEditors_Slider | The range slider. | SliderModel |
| TsgcColorPickerModel | sgcEditors_Color | The colour picker. | ColorModel |
| TsgcTokenModel | sgcEditors_Token | The token edit. | TokenModel |
| TsgcRatingModel | sgcEditors_Rating | The rating. | RatingModel |
| TsgcSpinModel | sgcEditors_Spin | The spin edit. | SpinModel |

A model publishes the same value properties as its control, such as Date, Value or Tokens, plus members for the hosts, such as HitTest and the rectangles of its parts.

### Size and input

A model lays itself out and hit tests in logical pixels, at the size of the last Render or the size given to SetViewSize (Width and Height on TsgcCalendarModel). Render once, or give the size, before you send mouse input to a model you host yourself.

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `uint AccentColor { get; set; }` | `uint` | The ARGB accent. 0 (default) uses the accent of the theme. |
| `bool Enabled { get; set; }` | `bool` | A disabled model takes no input and draws the disabled colours. Default True. |
| `string ErrorText { get; set; }` | `string` | |
| `bool Focused { get; set; }` | `bool` | Public. Draws the focus ring in the overlay. The hosts set it when the control gets and loses the focus. |
| `int HotPart { get; set; }` | `int` | Public. The part under the mouse, 0 when there is none. Each model numbers its own parts. |
| `TsgcEditorMeasureEvent OnMeasure { get; set; }` | [TsgcEditorMeasureEvent](TsgcEditorMeasureEvent.md) | function (const aText: string; const aFont: TsgcUIFontStyle): Double. Measures a text with the font of the host, in device pixels. |
| `TsgcEditorModelChangeEvent OnModelChange { get; set; }` | [TsgcEditorModelChangeEvent](TsgcEditorModelChangeEvent.md) | (Sender; aKind: TsgcEditorChangeKind). eckContent: draw the content layer again. eckOverlay: draw only the overlay. eckValue: the value changed. eckLayout: the parts moved, so place the inner edit again. |
| `TsgcEditorsPainter Painter { get; }` | [TsgcEditorsPainter](TsgcEditorsPainter.md) | Public, read only. The theme colours and the frame, focus ring, chevron and spin arrow drawing of the last render. |
| `bool ReadOnly { get; set; }` | `bool` | The model takes no input that changes the value. Default False. |
| `bool Required { get; set; }` | `bool` | |
| `TsgcUITextStyle TextStyle { get; set; }` | [TsgcUITextStyle](TsgcUITextStyle.md) | Size, Bold and Color of the text. |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](TsgcUITheme.md) | utDefault (default, follows the application theme), utLight or utDark. See Themes. |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `void Assign(object Source)` | `void` | Copies the options and the value of another model of the same class. |
| `void BeginUpdate()` | `void` | Group several changes. EndUpdate of the outer pair sends each pending change kind once. |
| `void EndUpdate()` | `void` | Group several changes. EndUpdate of the outer pair sends each pending change kind once. |
| `bool IsInvalid()` | `bool` | |
| `bool IsUpdating()` | `bool` | True between BeginUpdate and EndUpdate. |
| `bool KeyDown(ref ushort aKey, TsgcEditorShiftState aShift)` | `bool` | A key, as a Windows virtual key code. The CS_EDITORS_KEY_* constants hold the codes, and FireMonkey uses the same values. True when the model handled it. |
| `bool KeyPress(ref char aKey)` | `bool` | A character. True when the model handled it. |
| `double MeasureText(string aText, TsgcUIFontStyle aFont)` | `double` | The width of a text in device pixels: OnMeasure when it is assigned, else the font embedded in sgcUICore. |
| `bool MouseDown(TsgcEditorMouseButton aButton, TsgcEditorShiftState aShift, double aX, double aY)` | `bool` | A mouse button, embLeft, embRight or embMiddle, at aX and aY in logical pixels. True when the model handled it. |
| `bool MouseLeave()` | `bool` | The pointer and the wheel, in logical pixels. A wheel notch is 120. |
| `bool MouseMove(TsgcEditorShiftState aShift, double aX, double aY)` | `bool` | The pointer and the wheel, in logical pixels. A wheel notch is 120. |
| `bool MouseUp(TsgcEditorMouseButton aButton, TsgcEditorShiftState aShift, double aX, double aY)` | `bool` | A mouse button, embLeft, embRight or embMiddle, at aX and aY in logical pixels. True when the model handled it. |
| `bool MouseWheel(TsgcEditorShiftState aShift, int aWheelDelta, double aX, double aY)` | `bool` | The pointer and the wheel, in logical pixels. A wheel notch is 120. |
| `void Render(TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale)` | `void` | Draws the content layer on any TsgcUICanvas. aWidth and aHeight are device pixels. |
| `void RenderOverlay(TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale)` | `void` | Draws the overlay on top of the content layer. |
| `void SaveToSVG(Stream aStream, int aWidth, int aHeight, double aScale)` | `void` | The same into an SVG. |
| `void SaveToSVG(string aFileName, int aWidth, int aHeight, double aScale)` | `void` | The same into an SVG. |

