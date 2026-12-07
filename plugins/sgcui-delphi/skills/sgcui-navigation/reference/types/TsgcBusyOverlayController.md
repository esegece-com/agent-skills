# TsgcBusyOverlayController

kind: class
unit: sgcNavigation_Busy

## Properties

| Delphi | Type |
| --- | --- |
| `BusyCount: Integer (read-only)` | `Integer` |
| `Message: string` | `string` |
| `Progress: Integer` | `Integer` |
| `Cancelled: Boolean (read-only)` | `Boolean` |
| `Visible: Boolean (read-only)` | `Boolean` |
| `Opacity: Double (read-only)` | `Double` |
| `Phase: Double (read-only)` | `Double` |
| `Hot: TsgcBusyOverlayPart (read-only)` | [TsgcBusyOverlayPart](./TsgcBusyOverlayPart.md) |
| `Layout: TsgcBusyOverlayLayout (read-only)` | [TsgcBusyOverlayLayout](./TsgcBusyOverlayLayout.md) |
| `TimerInterval: Integer (read-only)` | `Integer` |
| `Animate: Boolean` | `Boolean` |
| `Delay: Integer` | `Integer` |
| `Dim: Boolean` | `Boolean` |
| `ShowCancel: Boolean` | `Boolean` |

## Events

| Delphi | Type |
| --- | --- |
| `OnCancel: TNotifyEvent` | `TNotifyEvent` |
| `OnShow: TNotifyEvent` | `TNotifyEvent` |
| `OnHide: TNotifyEvent` | `TNotifyEvent` |

## Methods

```pascal
function BeginBusy(const aMessage: string = ''): Integer;
function EndBusy: Integer;
procedure Reset;
procedure Cancel;
procedure Tick(aNowMs: Cardinal);
procedure PointerMove(X, Y: Integer);
procedure PointerDown(X, Y: Integer);
procedure PointerUp(X, Y: Integer);
procedure PointerLeave;
function KeyDown(aKey: TsgcBusyOverlayKey): Boolean;
function HitTest(X, Y: Integer): TsgcBusyOverlayPart;
procedure AssignLayout(const aLayout: TsgcBusyOverlayLayout);
function IsBusy: Boolean;
function DisplayMessage: string;
function UseAnimation: Boolean;
```

