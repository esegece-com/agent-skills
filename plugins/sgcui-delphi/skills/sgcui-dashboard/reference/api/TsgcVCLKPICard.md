# TsgcVCLKPICard

unit: sgcDashboard_KPI_VCL

Add `sgcDashboard_KPI_VCL` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcDashboard_KPI_VCL

**TsgcVCLKPICard** is the VCL KPI card, Windows only. The control owns a TsgcDashboardKPI, publishes its properties and paints it through the sgcUICore VCL control base. A change only schedules a new frame, so AddValue may be called from any thread and the card repaints on the main thread, at most MaxFPS times per second.

### Example

Updating a card with a new reading:

```pascal
procedure UpdateCard(aCard: TsgcVCLKPICard; aOld, aNew: Double);
begin
  aCard.Value := FormatFloat('#,##0', aNew);
  // AddValue is thread-safe, the card repaints on the main thread
  aCard.AddValue(aNew);
  if aNew > aOld then
    aCard.Trend := ktUp
  else if aNew < aOld then
    aCard.Trend := ktDown
  else
    aCard.Trend := ktNeutral;
  aCard.TrendValue := FormatFloat('+0.0;-0.0', aNew - aOld);
end;
```

A "Failed tests" card, where a lower value is better:

```pascal
procedure UpdateFailedTests(KPICard: TsgcVCLKPICard; aOld, aNew: Integer);
begin
  KPICard.Title := 'Failed tests';
  KPICard.Value := IntToStr(aNew);
  // a lower value is better: down is green, up is red
  KPICard.TrendPolarity := ktpLowerIsBetter;
  if aNew > aOld then
    KPICard.Trend := ktUp
  else if aNew < aOld then
    KPICard.Trend := ktDown
  else
    KPICard.Trend := ktNeutral;
  KPICard.TrendValue := IntToStr(aNew - aOld);
end;
```

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `KPI: TsgcDashboardKPI (read-only)` | [TsgcDashboardKPI](../types/TsgcDashboardKPI.md) | `__property TsgcDashboardKPI * KPI /* read-only */;` | The card model, also usable for headless PNG and SVG output with the size of your choice. |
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
| `Color` |  | `__property Color;` |  |
| `Constraints: TSizeConstraints` | `TSizeConstraints` | `__property TSizeConstraints * Constraints;` |  |
| `Enabled: Boolean` | `Boolean` | `__property bool Enabled;` |  |
| `ParentColor: Boolean` | `Boolean` | `__property bool ParentColor;` |  |
| `ParentShowHint: Boolean` | `Boolean` | `__property bool ParentShowHint;` |  |
| `PopupMenu` |  | `__property PopupMenu;` |  |
| `ShowHint: Boolean` | `Boolean` | `__property bool ShowHint;` |  |
| `Visible: Boolean` | `Boolean` | `__property bool Visible;` |  |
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
| `OnContextPopup: TContextPopupEvent` | `TContextPopupEvent` | `__property TContextPopupEvent OnContextPopup;` |  |
| `OnDblClick: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnDblClick;` |  |
| `OnMouseDown: TMouseEvent` | `TMouseEvent` | `__property TMouseEvent OnMouseDown;` |  |
| `OnMouseMove: TMouseMoveEvent` | `TMouseMoveEvent` | `__property TMouseMoveEvent OnMouseMove;` |  |
| `OnMouseUp: TMouseEvent` | `TMouseEvent` | `__property TMouseEvent OnMouseUp;` |  |
| `OnResize: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnResize;` | The card was resized. |

## Methods

Delphi

```pascal
procedure AddValue(aValue: Double);
procedure ClearValues;
procedure ContentChanged;
procedure OverlayChanged;
function ClientToLogical(const aPoint: TPoint): TPoint;
function LogicalToClient(const aRect: TRect): TRect;
function GetAccRoot: TsgcUIAccElement;
```

C++Builder

```cpp
void __fastcall AddValue(double aValue);
void __fastcall ClearValues();
void __fastcall ContentChanged();
void __fastcall OverlayChanged();
TPoint __fastcall ClientToLogical(const TPoint &aPoint);
TRect __fastcall LogicalToClient(const TRect &aRect);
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

