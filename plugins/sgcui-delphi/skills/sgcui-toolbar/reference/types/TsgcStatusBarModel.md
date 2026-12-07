# TsgcStatusBarModel

kind: class
unit: sgcToolbar_Model

## Overview

**Unit:** sgcToolbar_Model

**TsgcStatusBarModel** is the framework neutral model of a status bar. Every status bar owns one, available through its **Model** property. Its three setters are thread-safe: they take the lock of the model, change the value and fire OnChange from the calling thread, and only when the value changed. Every other property is meant for the main thread.

### Example

```pascal
uses
  SysUtils,
  sgcUICore_Theme, sgcToolbar_Model;

var
  oModel: TsgcStatusBarModel;
begin
  oModel := TsgcStatusBarModel.Create;
  try
    oModel.Theme := utDark;
    oModel.SizeGrip := False;
    oModel.Panels.Add.Spring := True;
    oModel.Panels.Add.Kind := spkIndicator;
    // thread-safe setters: an index out of range is ignored
    oModel.SetPanelText(0, 'Connected to feed');
    oModel.SetIndicator(1, sisWarning);
    WriteLn('warning colour: ', IntToHex(oModel.GetIndicatorColor(sisWarning), 8));
    oModel.SaveToSVG('status_dark.svg', 400, 24);
  finally
    oModel.Free;
  end;
end;
```

## Properties

| Delphi | Type | Description |
| --- | --- | --- |
| `GripRect: TsgcUIRect (read-only)` | [TsgcUIRect](./TsgcUIRect.md) | The size grip of the last layout in device pixels, empty when SizeGrip is False. |
| `Owner: TPersistent` | `TPersistent` | The component that owns the model, used for the name path at design time. |
| `Panels: TsgcStatusBarPanels` | [TsgcStatusBarPanels](./TsgcStatusBarPanels.md) | The published properties of the status bar, see TsgcVCLStatusBar. |
| `Theme: TsgcUITheme` | [TsgcUITheme](./TsgcUITheme.md) | The published properties of the status bar, see TsgcVCLStatusBar. |
| `AccentColor: TsgcUIColor` | `TsgcUIColor` | The published properties of the status bar, see TsgcVCLStatusBar. |
| `SizeGrip: Boolean` | `Boolean` | The published properties of the status bar, see TsgcVCLStatusBar. |

## Events

| Delphi | Type | Description |
| --- | --- | --- |
| `OnChange: TNotifyEvent` | `TNotifyEvent` | The model changed. After a thread-safe setter it fires in the calling thread, and the bars marshal the repaint to the main thread. |

## Methods

```pascal
procedure Assign(Source: TPersistent);
procedure BeginUpdate;
procedure EndUpdate;
procedure Lock;
procedure Unlock;
function GetAccent: TsgcUIColor;
function GetIndicatorColor(aState: TsgcStatusIndicatorState): TsgcUIColor;
procedure SetPanelText(aIndex: Integer; const aText: string);
procedure SetProgress(aIndex: Integer; aValue: Integer);
procedure SetIndicator(aIndex: Integer; aState: TsgcStatusIndicatorState);
procedure SetPanelVisible(aIndex: Integer; aValue: Boolean);
procedure Layout(aWidth, aHeight: Integer; aScale: Double; aMeasure: TsgcToolbarMeasureEvent);
procedure Layout(aWidth, aHeight: Integer; aScale: Double; aCanvas: TsgcUICanvas);
function HitTest(aX, aY: Double): Integer;
procedure Render(aCanvas: TsgcUICanvas; aWidth, aHeight: Integer; aScale: Double = 1);
procedure SaveToPNG(aStream: TStream; aWidth, aHeight: Integer; aScale: Double = 1);
procedure SaveToPNG(const aFileName: string; aWidth, aHeight: Integer; aScale: Double = 1);
procedure SaveToSVG(aStream: TStream; aWidth, aHeight: Integer; aScale: Double = 1);
procedure SaveToSVG(const aFileName: string; aWidth, aHeight: Integer; aScale: Double = 1);
```

| Methods | Description |
| --- | --- |
| `BeginUpdate` | Groups changes into a single OnChange. |
| `EndUpdate` | Groups changes into a single OnChange. |
| `Lock` | The lock that guards Text, Progress, IndicatorState and Visible. |
| `Unlock` | The lock that guards Text, Progress, IndicatorState and Visible. |
| `GetAccent` | AccentColor, or the accent of the theme when it is 0. |
| `GetIndicatorColor` | The colour of an indicator state in the current theme. |
| `SetPanelText` | The thread-safe setters. An invalid index is ignored. SetPanelVisible shows or hides a panel, and OnChange fires only when the value changed. |
| `SetProgress` | The thread-safe setters. An invalid index is ignored. SetPanelVisible shows or hides a panel, and OnChange fires only when the value changed. |
| `SetIndicator` | The thread-safe setters. An invalid index is ignored. SetPanelVisible shows or hides a panel, and OnChange fires only when the value changed. |
| `SetPanelVisible` | The thread-safe setters. An invalid index is ignored. SetPanelVisible shows or hides a panel, and OnChange fires only when the value changed. |
| `Layout` | Computes the panel rectangles: the fixed widths first, then the AutoSize panels by their text, then the Spring panels share what is left, never below 0. The size grip is reserved at the right when SizeGrip is True. |
| `HitTest` | The panel at a point of the last layout, or -1. |
| `Render` | Paint the bar on a canvas or write it as an image, as for TsgcToolbarModel. |
| `SaveToPNG` | Paint the bar on a canvas or write it as an image, as for TsgcToolbarModel. |
| `SaveToSVG` | Paint the bar on a canvas or write it as an image, as for TsgcToolbarModel. |

## Method details

### BeginUpdate

Groups changes into a single OnChange.

```pascal
procedure BeginUpdate;
```

```cpp
void __fastcall BeginUpdate();
```

### EndUpdate

Groups changes into a single OnChange.

```pascal
procedure EndUpdate;
```

```cpp
void __fastcall EndUpdate();
```

### Lock

The lock that guards Text, Progress, IndicatorState and Visible.

```pascal
procedure Lock;
```

```cpp
void __fastcall Lock();
```

### Unlock

The lock that guards Text, Progress, IndicatorState and Visible.

```pascal
procedure Unlock;
```

```cpp
void __fastcall Unlock();
```

### GetAccent

AccentColor, or the accent of the theme when it is 0.

```pascal
function GetAccent: TsgcUIColor;
```

```cpp
TsgcUIColor __fastcall GetAccent();
```

**Returns:** TsgcUIColor

### GetIndicatorColor

The colour of an indicator state in the current theme.

```pascal
function GetIndicatorColor(aState: TsgcStatusIndicatorState): TsgcUIColor;
```

```cpp
TsgcUIColor __fastcall GetIndicatorColor(TsgcStatusIndicatorState aState);
```

**Returns:** TsgcUIColor

### SetPanelText

The thread-safe setters. An invalid index is ignored. SetPanelVisible shows or hides a panel, and OnChange fires only when the value changed.

```pascal
procedure SetPanelText(aIndex: Integer; const aText: string);
```

```cpp
void __fastcall SetPanelText(int aIndex, const UnicodeString aText);
```

### SetProgress

The thread-safe setters. An invalid index is ignored. SetPanelVisible shows or hides a panel, and OnChange fires only when the value changed.

```pascal
procedure SetProgress(aIndex: Integer; aValue: Integer);
```

```cpp
void __fastcall SetProgress(int aIndex, int aValue);
```

### SetIndicator

The thread-safe setters. An invalid index is ignored. SetPanelVisible shows or hides a panel, and OnChange fires only when the value changed.

```pascal
procedure SetIndicator(aIndex: Integer; aState: TsgcStatusIndicatorState);
```

```cpp
void __fastcall SetIndicator(int aIndex, TsgcStatusIndicatorState aState);
```

### SetPanelVisible

The thread-safe setters. An invalid index is ignored. SetPanelVisible shows or hides a panel, and OnChange fires only when the value changed.

```pascal
procedure SetPanelVisible(aIndex: Integer; aValue: Boolean);
```

```cpp
void __fastcall SetPanelVisible(int aIndex, bool aValue);
```

### Layout

Computes the panel rectangles: the fixed widths first, then the AutoSize panels by their text, then the Spring panels share what is left, never below 0. The size grip is reserved at the right when SizeGrip is True.

```pascal
procedure Layout(aWidth, aHeight: Integer; aScale: Double; aMeasure: TsgcToolbarMeasureEvent);
procedure Layout(aWidth, aHeight: Integer; aScale: Double; aCanvas: TsgcUICanvas);
```

```cpp
void __fastcall Layout(int aWidth, int aHeight, double aScale, TsgcToolbarMeasureEvent aMeasure);
void __fastcall Layout(int aWidth, int aHeight, double aScale, TsgcUICanvas * aCanvas);
```

### HitTest

The panel at a point of the last layout, or -1.

```pascal
function HitTest(aX, aY: Double): Integer;
```

```cpp
int __fastcall HitTest(double aX, double aY);
```

**Returns:** Integer

### Render

Paint the bar on a canvas or write it as an image, as for TsgcToolbarModel.

```pascal
procedure Render(aCanvas: TsgcUICanvas; aWidth, aHeight: Integer; aScale: Double = 1);
```

```cpp
void __fastcall Render(TsgcUICanvas * aCanvas, int aWidth, int aHeight, double aScale = 1);
```

### SaveToPNG

Paint the bar on a canvas or write it as an image, as for TsgcToolbarModel.

```pascal
procedure SaveToPNG(aStream: TStream; aWidth, aHeight: Integer; aScale: Double = 1);
procedure SaveToPNG(const aFileName: string; aWidth, aHeight: Integer; aScale: Double = 1);
```

```cpp
void __fastcall SaveToPNG(TStream * aStream, int aWidth, int aHeight, double aScale = 1);
void __fastcall SaveToPNG(const UnicodeString aFileName, int aWidth, int aHeight, double aScale = 1);
```

### SaveToSVG

Paint the bar on a canvas or write it as an image, as for TsgcToolbarModel.

```pascal
procedure SaveToSVG(aStream: TStream; aWidth, aHeight: Integer; aScale: Double = 1);
procedure SaveToSVG(const aFileName: string; aWidth, aHeight: Integer; aScale: Double = 1);
```

```cpp
void __fastcall SaveToSVG(TStream * aStream, int aWidth, int aHeight, double aScale = 1);
void __fastcall SaveToSVG(const UnicodeString aFileName, int aWidth, int aHeight, double aScale = 1);
```

