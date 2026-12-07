# TsgcFMXKPICard

unit: sgcDashboard_KPI_FMX

Add `sgcDashboard_KPI_FMX` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcDashboard_KPI_FMX

**TsgcFMXKPICard** is the FireMonkey KPI card, available from Delphi XE6. It has the same members as TsgcVCLKPICard and paints the same TsgcDashboardKPI model.

### Example

```pascal
procedure ConfigureCard(aCard: TsgcFMXKPICard);
begin
  aCard.Title := 'CPU';
  aCard.Icon := '%';
  aCard.FooterText := 'last 60 samples';
  // $AARRGGBB, 0 uses the accent colour of the theme
  aCard.AccentColor := $FF0078D4;
  aCard.MaxPoints := 60;
  aCard.ClearValues;
end;
```

A latency card, where a higher value is bad news:

```pascal
procedure ConfigureLatencyCard(aCard: TsgcFMXKPICard);
begin
  aCard.Title := 'Latency';
  aCard.Value := '42 ms';
  aCard.Trend := ktUp;
  aCard.TrendValue := '+6 ms';
  // a higher latency is bad news: the up arrow is painted red
  aCard.TrendPolarity := ktpLowerIsBetter;
end;
```

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `KPI: TsgcDashboardKPI (read-only)` | [TsgcDashboardKPI](../types/TsgcDashboardKPI.md) | `__property TsgcDashboardKPI * KPI /* read-only */;` | The card model, also usable for headless PNG and SVG output. |
| `Title: string` | `string` | `__property UnicodeString Title;` | Caption at the top of the card. |
| `Value: string` | `string` | `__property UnicodeString Value;` | The big figure of the card, already formatted. |
| `Icon: string` | `string` | `__property UnicodeString Icon;` | A short text glyph drawn in an accent circle, for example '$' or '%'. Empty draws no icon. |
| `Trend: TsgcDashboardKPITrend` | [TsgcDashboardKPITrend](../types/TsgcDashboardKPITrend.md) | `__property TsgcDashboardKPITrend Trend;` | ktNone (default), ktUp, ktDown or ktNeutral. Draws the trend arrow, up or down as Trend says. Its colour comes from TrendPolarity: with the default polarity, green for up and red for down. |
| `TrendValue: string` | `string` | `__property UnicodeString TrendValue;` | Text next to the trend arrow, for example '+4.2 %'. |
| `TrendPolarity: TsgcDashboardKPITrendPolarity` | [TsgcDashboardKPITrendPolarity](../types/TsgcDashboardKPITrendPolarity.md) | `__property TsgcDashboardKPITrendPolarity TrendPolarity;` | Which trend direction is good news, see TsgcDashboardKPI. ktpHigherIsBetter (default) paints an up trend green and a down trend red, for sales or uptime. ktpLowerIsBetter paints a down trend green and an up trend red, for failed tests, error rate, latency or cost. ktpNeutral paints every trend in the muted text colour. A ktNeutral trend is always muted. |
| `FooterText: string` | `string` | `__property UnicodeString FooterText;` | Small text at the bottom of the card. |
| `AccentColor: TsgcUIColor` | `TsgcUIColor` | `__property TsgcUIColor AccentColor;` | $AARRGGBB colour of the icon circle and the sparkline. 0 (default) uses the accent colour of the theme. |
| `Theme: TsgcUITheme` | [TsgcUITheme](../types/TsgcUITheme.md) | `__property TsgcUITheme Theme;` | utDefault (default, follows the application theme), utLight or utDark. Inside a dashboard tile the tile sets it. |
| `MaxPoints: Integer` | `Integer` | `__property int MaxPoints;` | Number of values the sparkline keeps. Default 50. The oldest value is dropped when a new one arrives. |
| `Align` |  | `__property Align;` |  |
| `Anchors: TAnchors` | `TAnchors` | `__property TAnchors Anchors;` |  |
| `ClipChildren: Boolean` | `Boolean` | `__property bool ClipChildren;` |  |
| `ClipParent: Boolean` | `Boolean` | `__property bool ClipParent;` |  |
| `Cursor: TCursor` | `TCursor` | `__property TCursor Cursor;` |  |
| `Enabled: Boolean` | `Boolean` | `__property bool Enabled;` |  |
| `Locked: Boolean` | `Boolean` | `__property bool Locked;` |  |
| `Height` |  | `__property Height;` |  |
| `Hint: string` | `string` | `__property UnicodeString Hint;` |  |
| `HitTest` |  | `__property HitTest;` |  |
| `Padding` |  | `__property Padding;` |  |
| `Opacity` |  | `__property Opacity;` |  |
| `Margins` |  | `__property Margins;` |  |
| `PopupMenu` |  | `__property PopupMenu;` |  |
| `Position` |  | `__property Position;` |  |
| `RotationAngle` |  | `__property RotationAngle;` |  |
| `RotationCenter` |  | `__property RotationCenter;` |  |
| `Scale` |  | `__property Scale;` |  |
| `Size` |  | `__property Size;` |  |
| `Visible: Boolean` | `Boolean` | `__property bool Visible;` |  |
| `Width` |  | `__property Width;` |  |
| `ParentShowHint: Boolean` | `Boolean` | `__property bool ParentShowHint;` |  |
| `ShowHint: Boolean` | `Boolean` | `__property bool ShowHint;` |  |
| `FrameCount: Cardinal (read-only)` | `Cardinal` | `__property unsigned int FrameCount /* read-only */;` | Number of frames rendered since the control was created. |
| `OverlayFrameCount: Cardinal (read-only)` | `Cardinal` | `__property unsigned int OverlayFrameCount /* read-only */;` |  |
| `MaxFPS: Integer` | `Integer` | `__property int MaxFPS;` | Maximum number of frames per second of the control, inherited from the sgcUICore control base. |
| `BiDiMode: TBiDiMode` | `TBiDiMode` | `__property TBiDiMode BiDiMode;` |  |
| `ParentBiDiMode: Boolean` | `Boolean` | `__property bool ParentBiDiMode;` |  |
| `AccessibleName: string` | `string` | `__property UnicodeString AccessibleName;` |  |
| `AccessibleDescription: string` | `string` | `__property UnicodeString AccessibleDescription;` |  |

## Events

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `OnClick: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnClick;` | The card was clicked. |
| `OnDblClick: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnDblClick;` |  |
| `OnMouseDown: TMouseEvent` | `TMouseEvent` | `__property TMouseEvent OnMouseDown;` |  |
| `OnMouseMove: TMouseMoveEvent` | `TMouseMoveEvent` | `__property TMouseMoveEvent OnMouseMove;` |  |
| `OnMouseUp: TMouseEvent` | `TMouseEvent` | `__property TMouseEvent OnMouseUp;` |  |
| `OnMouseEnter: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnMouseEnter;` |  |
| `OnMouseLeave: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnMouseLeave;` |  |
| `OnPainting` |  | `__property OnPainting;` |  |
| `OnPaint` |  | `__property OnPaint;` |  |
| `OnResize: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnResize;` | The card was resized. |
| `OnResized` |  | `__property OnResized;` |  |

## Methods

Delphi

```pascal
procedure AddValue(aValue: Double);
procedure ClearValues;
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
void __fastcall ClearValues();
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
| `AddValue` | Adds a value to the sparkline. Thread-safe. NaN and infinite values are ignored. |
| `ClearValues` | Removes every sparkline value. |
| `ContentChanged` | Schedules a new frame. Thread-safe. The card calls it itself on every change. |

## Method details

### AddValue

Adds a value to the sparkline. Thread-safe. NaN and infinite values are ignored.

```pascal
procedure AddValue(aValue: Double);
```

```cpp
void __fastcall AddValue(double aValue);
```

### ClearValues

Removes every sparkline value.

```pascal
procedure ClearValues;
```

```cpp
void __fastcall ClearValues();
```

### ContentChanged

Schedules a new frame. Thread-safe. The card calls it itself on every change.

```pascal
procedure ContentChanged;
```

```cpp
void __fastcall ContentChanged();
```

