# TsgcVCLSparkline

unit: sgcCharts_Sparkline_VCL

Add `sgcCharts_Sparkline_VCL` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcCharts_Sparkline_VCL

**TsgcVCLSparkline** is a standalone sparkline control for the VCL, on Windows, Win32 and Win64, every Delphi version from Delphi 7 and C++Builder. Drop it from the **SGC Charts** palette page next to a label, in a panel or on a dashboard tile: it needs no TsgcChart, no series and no axes. Its default size is 120 x 32 pixels.

The control owns a TsgcChartSparkline, published as **Sparkline**, that holds the values and every option: the kind (line, area, column, win / loss), the markers, the band, the reference line, the colours, the range and the tooltip format. It paints it on a persistent raster at the PPI of the monitor, with a frame cap, and follows the application theme while **Theme** is utDefault. The FireMonkey counterpart is TsgcFMXSparkline.

### Mouse and tooltip

Moving the mouse over the control sets **Sparkline.HoverIndex** to the point under it, and leaving the control sets it back to -1. While **Sparkline.ShowTooltips** is True (the default), the control draws a dot on that point and a small tooltip with its value, formatted with **Sparkline.ValueFormat**. Both are drawn in the overlay, so a mouse move does not render the values again. Use **IndexAt** in OnClick or OnMouseDown to know which point was clicked. The control takes no keyboard input and has no keyboard shortcuts.

### Example: A temperature sparkline on a form

An area sparkline with a comfort band from 20 to 23, a target line at 21.5, the high, low and last points marked, and a missing sample (NaN) that breaks the line.

```pascal
uses
  Math,
  sgcUICore_Theme, sgcCharts_Sparkline, sgcCharts_Sparkline_VCL;

procedure TForm1.FormCreate(Sender: TObject);
var
  oSpark: TsgcVCLSparkline;
begin
  oSpark := TsgcVCLSparkline.Create(Self);
  oSpark.Parent := Self;
  oSpark.SetBounds(16, 16, 160, 36);
  oSpark.Theme := utDefault; // follows the application theme
  oSpark.Sparkline.Kind := cskArea;
  oSpark.Sparkline.Markers := [csmHigh, csmLow, csmLast];
  // the comfort band and the target line behind the values
  oSpark.Sparkline.ShowBand := True;
  oSpark.Sparkline.BandLow := 20;
  oSpark.Sparkline.BandHigh := 23;
  oSpark.Sparkline.ShowReferenceLine := True;
  oSpark.Sparkline.ReferenceValue := 21.5;
  oSpark.Sparkline.ValueFormat := '0.0';
  // NaN is a gap: the line and the area break there
  oSpark.SetValues([19.5, 20.1, 21.4, NaN, 23.0, 24.8, 22.3, 21.0]);
  oSpark.AddValue(21.6);
end;
```

A C++Builder program uses the same model members through `Sparkline`; see the C++Builder example in TsgcChartSparkline.

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `Sparkline: TsgcChartSparkline` | [TsgcChartSparkline](../types/TsgcChartSparkline.md) | `__property TsgcChartSparkline * Sparkline;` | The values and the options. Setting it assigns (copies) another sparkline. See TsgcChartSparkline for its members. |
| `Theme: TsgcUITheme` | [TsgcUITheme](../types/TsgcUITheme.md) | `__property TsgcUITheme Theme;` | Shortcut to **Sparkline.Theme**. Default utDefault, which follows the application theme. |
| `Align` |  | `__property Align;` |  |
| `Anchors: TAnchors` | `TAnchors` | `__property TAnchors Anchors;` |  |
| `Constraints: TSizeConstraints` | `TSizeConstraints` | `__property TSizeConstraints * Constraints;` |  |
| `DragCursor: TCursor` | `TCursor` | `__property TCursor DragCursor;` |  |
| `DragKind: TDragKind` | `TDragKind` | `__property TDragKind DragKind;` |  |
| `DragMode: TDragMode` | `TDragMode` | `__property TDragMode DragMode;` |  |
| `Enabled: Boolean` | `Boolean` | `__property bool Enabled;` |  |
| `Hint: string` | `string` | `__property UnicodeString Hint;` |  |
| `ParentShowHint: Boolean` | `Boolean` | `__property bool ParentShowHint;` |  |
| `PopupMenu` |  | `__property PopupMenu;` |  |
| `ShowHint: Boolean` | `Boolean` | `__property bool ShowHint;` |  |
| `Visible: Boolean` | `Boolean` | `__property bool Visible;` |  |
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
| `OnContextPopup: TContextPopupEvent` | `TContextPopupEvent` | `__property TContextPopupEvent OnContextPopup;` |  |
| `OnDblClick: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnDblClick;` |  |
| `OnDragDrop: TDragDropEvent` | `TDragDropEvent` | `__property TDragDropEvent OnDragDrop;` |  |
| `OnDragOver: TDragOverEvent` | `TDragOverEvent` | `__property TDragOverEvent OnDragOver;` |  |
| `OnEndDrag: TEndDragEvent` | `TEndDragEvent` | `__property TEndDragEvent OnEndDrag;` |  |
| `OnMouseDown: TMouseEvent` | `TMouseEvent` | `__property TMouseEvent OnMouseDown;` |  |
| `OnMouseMove: TMouseMoveEvent` | `TMouseMoveEvent` | `__property TMouseMoveEvent OnMouseMove;` |  |
| `OnMouseUp: TMouseEvent` | `TMouseEvent` | `__property TMouseEvent OnMouseUp;` |  |
| `OnResize: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnResize;` |  |
| `OnStartDrag: TStartDragEvent` | `TStartDragEvent` | `__property TStartDragEvent OnStartDrag;` |  |

## Methods

Delphi

```pascal
procedure AddValue(aValue: Double);
procedure SetValues(const aValues: array of Double);
procedure Clear;
function IndexAt(X, Y: Integer): Integer;
procedure ContentChanged;
procedure OverlayChanged;
function ClientToLogical(const aPoint: TPoint): TPoint;
function LogicalToClient(const aRect: TRect): TRect;
function GetAccRoot: TsgcUIAccElement;
```

C++Builder

```cpp
void __fastcall AddValue(double aValue);
void __fastcall SetValues(const double *aValues, const NativeInt aValues_High);
void __fastcall Clear();
int __fastcall IndexAt(int X, int Y);
void __fastcall ContentChanged();
void __fastcall OverlayChanged();
TPoint __fastcall ClientToLogical(const TPoint &aPoint);
TRect __fastcall LogicalToClient(const TRect &aRect);
TsgcUIAccElement * __fastcall GetAccRoot();
```

| Methods | Description |
| --- | --- |
| `AddValue` | Shortcut to **Sparkline.AddValue**: appends one value. |
| `SetValues` | Shortcut to **Sparkline.SetValues**: replaces all the values. |
| `Clear` | Shortcut to **Sparkline.Clear**: removes all the values. |
| `IndexAt` | Index of the point under the client point (X, Y), -1 for none. It is the **HitTest** of the sparkline at that point. |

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

Index of the point under the client point (X, Y), -1 for none. It is the **HitTest** of the sparkline at that point.

```pascal
function IndexAt(X, Y: Integer): Integer;
```

```cpp
int __fastcall IndexAt(int X, int Y);
```

**Returns:** Integer

