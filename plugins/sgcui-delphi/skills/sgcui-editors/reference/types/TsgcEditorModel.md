# TsgcEditorModel

kind: class
unit: sgcEditors_Types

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

### Example: Driving a slider model without a window

```pascal
uses
  SysUtils, Classes,
  sgcEditors_Types, sgcEditors_Slider;

type
  TModelLog = class
  public
    Lines: TStrings;
    procedure ModelChange(Sender: TObject; aKind: TsgcEditorChangeKind);
  end;

procedure TModelLog.ModelChange(Sender: TObject; aKind: TsgcEditorChangeKind);
const
  CKinds: array [TsgcEditorChangeKind] of string = ('content', 'overlay',
    'value', 'layout');
begin
  Lines.Add(CKinds[aKind]);
end;

procedure DriveSlider(aLog: TModelLog);
var
  oSlider: TsgcSliderModel;
  vKey: Word;
begin
  oSlider := TsgcSliderModel.Create;
  try
    oSlider.OnModelChange := aLog.ModelChange;
    // one notification per kind for the whole block
    oSlider.BeginUpdate;
    try
      oSlider.Max := 10;
      oSlider.Step := 1;
      oSlider.Value := 4;
      oSlider.ShowLabels := True;
    finally
      oSlider.EndUpdate;
    end;
    // the input a host sends: neutral key codes, logical pixels
    vKey := CS_EDITORS_KEY_RIGHT;
    if oSlider.KeyDown(vKey, []) then
      aLog.Lines.Add('Value ' + FloatToStr(oSlider.Value));
    // both layers into a PNG, 300 x 48 logical pixels at twice the size
    oSlider.Focused := True;
    oSlider.SaveToPNG('slider.png', 300, 48, 2);
  finally
    oSlider.Free;
  end;
end;
```

C++Builder: The same model in C++Builder:

```cpp
#include <vcl.h>
#include "sgcEditors_Types.hpp"
#include "sgcEditors_Slider.hpp"

class TModelLog : public TObject
{
public:
  TStrings *Lines;
  void __fastcall ModelChange(TObject *Sender, TsgcEditorChangeKind aKind);
};

void __fastcall TModelLog::ModelChange(TObject *Sender,
  TsgcEditorChangeKind aKind)
{
  static const char *Kinds[] = {"content", "overlay", "value", "layout"};
  Lines->Add(Kinds[static_cast<int>(aKind)]);
}

void __fastcall DriveSlider(TModelLog *Log)
{
  TsgcSliderModel *Slider = new TsgcSliderModel();
  try
  {
    Slider->OnModelChange = Log->ModelChange;
    // one notification per kind for the whole block
    Slider->BeginUpdate();
    try
    {
      Slider->Max = 10;
      Slider->Step = 1;
      Slider->Value = 4;
    }
    __finally
    {
      Slider->EndUpdate();
    }
    // the input a host sends: neutral key codes, logical pixels
    Word Key = CS_EDITORS_KEY_RIGHT;
    if (Slider->KeyDown(Key, TShiftState()))
      Log->Lines->Add(String("Value ") + FloatToStr(Slider->Value));
    Slider->SaveToPNG("slider.png", 300, 48, 2.0);
  }
  __finally
  {
    delete Slider;
  }
}
```

## Properties

| Delphi | Type | Description |
| --- | --- | --- |
| `Painter: TsgcEditorsPainter (read-only)` | [TsgcEditorsPainter](./TsgcEditorsPainter.md) | Public, read only. The theme colours and the frame, focus ring, chevron and spin arrow drawing of the last render. |
| `Focused: Boolean` | `Boolean` | Public. Draws the focus ring in the overlay. The hosts set it when the control gets and loses the focus. |
| `HotPart: Integer` | `Integer` | Public. The part under the mouse, 0 when there is none. Each model numbers its own parts. |
| `ErrorText: string` | `string` |  |
| `Required: Boolean` | `Boolean` |  |
| `Theme: TsgcUITheme` | [TsgcUITheme](./TsgcUITheme.md) | utDefault (default, follows the application theme), utLight or utDark. See Themes. |
| `AccentColor: TsgcUIColor` | `TsgcUIColor` | The ARGB accent. 0 (default) uses the accent of the theme. |
| `Enabled: Boolean` | `Boolean` | A disabled model takes no input and draws the disabled colours. Default True. |
| `ReadOnly: Boolean` | `Boolean` | The model takes no input that changes the value. Default False. |
| `TextStyle: TsgcUITextStyle` | [TsgcUITextStyle](./TsgcUITextStyle.md) | Size, Bold and Color of the text. |

## Events

| Delphi | Type | Description |
| --- | --- | --- |
| `OnModelChange: TsgcEditorModelChangeEvent` | [TsgcEditorModelChangeEvent](./TsgcEditorModelChangeEvent.md) | (Sender; aKind: TsgcEditorChangeKind). eckContent: draw the content layer again. eckOverlay: draw only the overlay. eckValue: the value changed. eckLayout: the parts moved, so place the inner edit again. |
| `OnMeasure: TsgcEditorMeasureEvent` | [TsgcEditorMeasureEvent](./TsgcEditorMeasureEvent.md) | function (const aText: string; const aFont: TsgcUIFontStyle): Double. Measures a text with the font of the host, in device pixels. |

## Methods

```pascal
procedure Assign(Source: TPersistent);
procedure BeginUpdate;
procedure EndUpdate;
function IsUpdating: Boolean;
function IsInvalid: Boolean;
function MeasureText(const aText: string; const aFont: TsgcUIFontStyle): Double;
function KeyDown(var aKey: Word; aShift: TShiftState): Boolean;
function KeyPress(var aKey: Char): Boolean;
function MouseDown(aButton: TsgcEditorMouseButton; aShift: TShiftState; aX, aY: Double): Boolean;
function MouseMove(aShift: TShiftState; aX, aY: Double): Boolean;
function MouseUp(aButton: TsgcEditorMouseButton; aShift: TShiftState; aX, aY: Double): Boolean;
function MouseWheel(aShift: TShiftState; aWheelDelta: Integer; aX, aY: Double): Boolean;
function MouseLeave: Boolean;
procedure Render(aCanvas: TsgcUICanvas; aWidth, aHeight: Integer; aScale: Double = 1);
procedure RenderOverlay(aCanvas: TsgcUICanvas; aWidth, aHeight: Integer; aScale: Double = 1);
procedure SaveToPNG(aStream: TStream; aWidth, aHeight: Integer; aScale: Double = 1);
procedure SaveToPNG(const aFileName: string; aWidth, aHeight: Integer; aScale: Double = 1);
procedure SaveToSVG(aStream: TStream; aWidth, aHeight: Integer; aScale: Double = 1);
procedure SaveToSVG(const aFileName: string; aWidth, aHeight: Integer; aScale: Double = 1);
```

| Methods | Description |
| --- | --- |
| `Assign` | Copies the options and the value of another model of the same class. |
| `BeginUpdate` | Group several changes. EndUpdate of the outer pair sends each pending change kind once. |
| `EndUpdate` | Group several changes. EndUpdate of the outer pair sends each pending change kind once. |
| `IsUpdating` | True between BeginUpdate and EndUpdate. |
| `MeasureText` | The width of a text in device pixels: OnMeasure when it is assigned, else the font embedded in sgcUICore. |
| `KeyDown` | A key, as a Windows virtual key code. The CS_EDITORS_KEY_* constants hold the codes, and FireMonkey uses the same values. True when the model handled it. |
| `KeyPress` | A character. True when the model handled it. |
| `MouseDown` | A mouse button, embLeft, embRight or embMiddle, at aX and aY in logical pixels. True when the model handled it. |
| `MouseMove` | The pointer and the wheel, in logical pixels. A wheel notch is 120. |
| `MouseUp` | A mouse button, embLeft, embRight or embMiddle, at aX and aY in logical pixels. True when the model handled it. |
| `MouseWheel` | The pointer and the wheel, in logical pixels. A wheel notch is 120. |
| `MouseLeave` | The pointer and the wheel, in logical pixels. A wheel notch is 120. |
| `Render` | Draws the content layer on any TsgcUICanvas. aWidth and aHeight are device pixels. |
| `RenderOverlay` | Draws the overlay on top of the content layer. |
| `SaveToPNG` | Draws both layers into a PNG. aWidth and aHeight are logical pixels and aScale multiplies them. |
| `SaveToSVG` | The same into an SVG. |

## Method details

### Assign

Copies the options and the value of another model of the same class.

```pascal
procedure Assign(Source: TPersistent);
```

```cpp
void __fastcall Assign(TPersistent * Source);
```

### BeginUpdate

Group several changes. EndUpdate of the outer pair sends each pending change kind once.

```pascal
procedure BeginUpdate;
```

```cpp
void __fastcall BeginUpdate();
```

### EndUpdate

Group several changes. EndUpdate of the outer pair sends each pending change kind once.

```pascal
procedure EndUpdate;
```

```cpp
void __fastcall EndUpdate();
```

### IsUpdating

True between BeginUpdate and EndUpdate.

```pascal
function IsUpdating: Boolean;
```

```cpp
bool __fastcall IsUpdating();
```

**Returns:** Boolean

### MeasureText

The width of a text in device pixels: OnMeasure when it is assigned, else the font embedded in sgcUICore.

```pascal
function MeasureText(const aText: string; const aFont: TsgcUIFontStyle): Double;
```

```cpp
double __fastcall MeasureText(const UnicodeString aText, const TsgcUIFontStyle &aFont);
```

**Returns:** Double

### KeyDown

A key, as a Windows virtual key code. The CS_EDITORS_KEY_* constants hold the codes, and FireMonkey uses the same values. True when the model handled it.

```pascal
function KeyDown(var aKey: Word; aShift: TShiftState): Boolean;
```

```cpp
bool __fastcall KeyDown(unsigned short &aKey, TShiftState aShift);
```

**Returns:** Boolean

### KeyPress

A character. True when the model handled it.

```pascal
function KeyPress(var aKey: Char): Boolean;
```

```cpp
bool __fastcall KeyPress(wchar_t &aKey);
```

**Returns:** Boolean

### MouseDown

A mouse button, embLeft, embRight or embMiddle, at aX and aY in logical pixels. True when the model handled it.

```pascal
function MouseDown(aButton: TsgcEditorMouseButton; aShift: TShiftState; aX, aY: Double): Boolean;
```

```cpp
bool __fastcall MouseDown(TsgcEditorMouseButton aButton, TShiftState aShift, double aX, double aY);
```

**Returns:** Boolean

### MouseMove

The pointer and the wheel, in logical pixels. A wheel notch is 120.

```pascal
function MouseMove(aShift: TShiftState; aX, aY: Double): Boolean;
```

```cpp
bool __fastcall MouseMove(TShiftState aShift, double aX, double aY);
```

**Returns:** Boolean

### MouseUp

A mouse button, embLeft, embRight or embMiddle, at aX and aY in logical pixels. True when the model handled it.

```pascal
function MouseUp(aButton: TsgcEditorMouseButton; aShift: TShiftState; aX, aY: Double): Boolean;
```

```cpp
bool __fastcall MouseUp(TsgcEditorMouseButton aButton, TShiftState aShift, double aX, double aY);
```

**Returns:** Boolean

### MouseWheel

The pointer and the wheel, in logical pixels. A wheel notch is 120.

```pascal
function MouseWheel(aShift: TShiftState; aWheelDelta: Integer; aX, aY: Double): Boolean;
```

```cpp
bool __fastcall MouseWheel(TShiftState aShift, int aWheelDelta, double aX, double aY);
```

**Returns:** Boolean

### MouseLeave

The pointer and the wheel, in logical pixels. A wheel notch is 120.

```pascal
function MouseLeave: Boolean;
```

```cpp
bool __fastcall MouseLeave();
```

**Returns:** Boolean

### Render

Draws the content layer on any TsgcUICanvas. aWidth and aHeight are device pixels.

```pascal
procedure Render(aCanvas: TsgcUICanvas; aWidth, aHeight: Integer; aScale: Double = 1);
```

```cpp
void __fastcall Render(TsgcUICanvas * aCanvas, int aWidth, int aHeight, double aScale = 1);
```

### RenderOverlay

Draws the overlay on top of the content layer.

```pascal
procedure RenderOverlay(aCanvas: TsgcUICanvas; aWidth, aHeight: Integer; aScale: Double = 1);
```

```cpp
void __fastcall RenderOverlay(TsgcUICanvas * aCanvas, int aWidth, int aHeight, double aScale = 1);
```

### SaveToPNG

Draws both layers into a PNG. aWidth and aHeight are logical pixels and aScale multiplies them.

```pascal
procedure SaveToPNG(aStream: TStream; aWidth, aHeight: Integer; aScale: Double = 1);
procedure SaveToPNG(const aFileName: string; aWidth, aHeight: Integer; aScale: Double = 1);
```

```cpp
void __fastcall SaveToPNG(TStream * aStream, int aWidth, int aHeight, double aScale = 1);
void __fastcall SaveToPNG(const UnicodeString aFileName, int aWidth, int aHeight, double aScale = 1);
```

### SaveToSVG

The same into an SVG.

```pascal
procedure SaveToSVG(aStream: TStream; aWidth, aHeight: Integer; aScale: Double = 1);
procedure SaveToSVG(const aFileName: string; aWidth, aHeight: Integer; aScale: Double = 1);
```

```cpp
void __fastcall SaveToSVG(TStream * aStream, int aWidth, int aHeight, double aScale = 1);
void __fastcall SaveToSVG(const UnicodeString aFileName, int aWidth, int aHeight, double aScale = 1);
```

