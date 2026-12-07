# TsgcFMXSparkline

unit: sgcCharts_Sparkline_FMX

Add `sgcCharts_Sparkline_FMX` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcCharts_Sparkline_FMX

**TsgcFMXSparkline** is a standalone sparkline control for FireMonkey, on Windows, macOS, iOS and Android. The unit compiles to nothing unless `SGC_CHARTS_FMX` is defined, which requires Delphi XE6 or later. It is registered on the **SGC Charts** palette page of FireMonkey projects and needs no TsgcChart, no series and no axes.

The control owns a TsgcChartSparkline, published as **Sparkline**, that holds the values and every option: the kind (line, area, column, win / loss), the markers, the band, the reference line, the colours, the range and the tooltip format. It paints it on a persistent raster at the scale of the scene, with a frame cap, and follows the application theme while **Theme** is utDefault. The VCL counterpart is TsgcVCLSparkline, with the same members.

### Mouse and tooltip

Moving the mouse over the control sets **Sparkline.HoverIndex** to the point under it, and leaving the control sets it back to -1. While **Sparkline.ShowTooltips** is True (the default), the control draws a dot on that point and a small tooltip with its value, formatted with **Sparkline.ValueFormat**. Both are drawn in the overlay, so a mouse move does not render the values again. The control takes no keyboard input and has no keyboard shortcuts.

### Example: Monthly results as columns

A column sparkline across the top of a FireMonkey form, with the negative months and the best month highlighted.

```pascal
uses
  FMX.Types,
  sgcCharts_Sparkline, sgcCharts_Sparkline_FMX;

procedure TForm2.FormCreate(Sender: TObject);
var
  oSpark: TsgcFMXSparkline;
begin
  oSpark := TsgcFMXSparkline.Create(Self);
  oSpark.Parent := Self;
  oSpark.Align := TAlignLayout.Top;
  oSpark.Height := 40;
  oSpark.Sparkline.Kind := cskColumn;
  oSpark.Sparkline.Markers := [csmNegative, csmHigh];
  oSpark.Sparkline.ValueFormat := '#,##0';
  oSpark.SetValues([1200, 950, -300, 1800, 400, -150, 2100]);
end;
```

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `Sparkline: TsgcChartSparkline` | [TsgcChartSparkline](../types/TsgcChartSparkline.md) | `__property TsgcChartSparkline * Sparkline;` | The values and the options. Setting it assigns (copies) another sparkline. See TsgcChartSparkline for its members. |
| `Theme: TsgcUITheme` | [TsgcUITheme](../types/TsgcUITheme.md) | `__property TsgcUITheme Theme;` | Shortcut to **Sparkline.Theme**. Default utDefault, which follows the application theme. |
| `Align` |  | `__property Align;` |  |
| `Anchors: TAnchors` | `TAnchors` | `__property TAnchors Anchors;` |  |
| `ClipChildren: Boolean` | `Boolean` | `__property bool ClipChildren;` |  |
| `Enabled: Boolean` | `Boolean` | `__property bool Enabled;` |  |
| `Height` |  | `__property Height;` |  |
| `HitTest` |  | `__property HitTest;` |  |
| `Margins` |  | `__property Margins;` |  |
| `Opacity` |  | `__property Opacity;` |  |
| `Padding` |  | `__property Padding;` |  |
| `PopupMenu` |  | `__property PopupMenu;` |  |
| `Position` |  | `__property Position;` |  |
| `Size` |  | `__property Size;` |  |
| `Visible: Boolean` | `Boolean` | `__property bool Visible;` |  |
| `Width` |  | `__property Width;` |  |
| `FrameCount: Cardinal (read-only)` | `Cardinal` | `__property unsigned int FrameCount /* read-only */;` |  |
| `OverlayFrameCount: Cardinal (read-only)` | `Cardinal` | `__property unsigned int OverlayFrameCount /* read-only */;` |  |
| `MaxFPS: Integer` | `Integer` | `__property int MaxFPS;` |  |
| `BiDiMode: TBiDiMode` | `TBiDiMode` | `__property TBiDiMode BiDiMode;` |  |
| `ParentBiDiMode: Boolean` | `Boolean` | `__property bool ParentBiDiMode;` |  |
| `AccessibleName: string` | `string` | `__property UnicodeString AccessibleName;` |  |
| `AccessibleDescription: string` | `string` | `__property UnicodeString AccessibleDescription;` |  |

## Events

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `OnChange: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnChange;` | Fires after every change of the values or the options. |
| `OnClick: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnClick;` |  |
| `OnDblClick: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnDblClick;` |  |
| `OnMouseDown: TMouseEvent` | `TMouseEvent` | `__property TMouseEvent OnMouseDown;` |  |
| `OnMouseEnter: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnMouseEnter;` |  |
| `OnMouseLeave: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnMouseLeave;` |  |
| `OnMouseMove: TMouseMoveEvent` | `TMouseMoveEvent` | `__property TMouseMoveEvent OnMouseMove;` |  |
| `OnMouseUp: TMouseEvent` | `TMouseEvent` | `__property TMouseEvent OnMouseUp;` |  |
| `OnResize: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnResize;` |  |

## Methods

Delphi

```pascal
procedure AddValue(aValue: Double);
procedure SetValues(const aValues: array of Double);
procedure Clear;
function IndexAt(X, Y: Single): Integer;
class function DetectPixelOrder(var aData: TBitmapData): TsgcUIFMXPixelOrder;
class procedure CopyToBitmapData(aRasterizer: TsgcUIRasterizer; var aData: TBitmapData);
procedure ContentChanged;
procedure OverlayChanged;
function ResolvedBiDiMode: TBiDiMode;
function LogicalPoint(X, Y: Single): TPointF;
function GetAccRoot: TsgcUIAccElement;
```

C++Builder

```cpp
void __fastcall AddValue(double aValue);
void __fastcall SetValues(const double *aValues, const NativeInt aValues_High);
void __fastcall Clear();
int __fastcall IndexAt(float X, float Y);
static TsgcUIFMXPixelOrder __fastcall DetectPixelOrder(TBitmapData &aData);
static void __fastcall CopyToBitmapData(TsgcUIRasterizer * aRasterizer, TBitmapData &aData);
void __fastcall ContentChanged();
void __fastcall OverlayChanged();
TBiDiMode __fastcall ResolvedBiDiMode();
TPointF __fastcall LogicalPoint(float X, float Y);
TsgcUIAccElement * __fastcall GetAccRoot();
```

| Methods | Description |
| --- | --- |
| `AddValue` | Shortcut to **Sparkline.AddValue**: appends one value. |
| `SetValues` | Shortcut to **Sparkline.SetValues**: replaces all the values. |
| `Clear` | Shortcut to **Sparkline.Clear**: removes all the values. |
| `IndexAt` | Index of the point under the local point (X, Y), -1 for none. The point is converted to raster pixels with the scale of the scene before the **HitTest** of the sparkline. |

## Method details

### AddValue

Shortcut to **Sparkline.AddValue**: appends one value.

```pascal
procedure AddValue(aValue: Double);
```

```cpp
void __fastcall AddValue(double aValue);
```

### SetValues

Shortcut to **Sparkline.SetValues**: replaces all the values.

```pascal
procedure SetValues(const aValues: array of Double);
```

```cpp
void __fastcall SetValues(const double *aValues, const NativeInt aValues_High);
```

### Clear

Shortcut to **Sparkline.Clear**: removes all the values.

```pascal
procedure Clear;
```

```cpp
void __fastcall Clear();
```

### IndexAt

Index of the point under the local point (X, Y), -1 for none. The point is converted to raster pixels with the scale of the scene before the **HitTest** of the sparkline.

```pascal
function IndexAt(X, Y: Single): Integer;
```

```cpp
int __fastcall IndexAt(float X, float Y);
```

**Returns:** Integer

