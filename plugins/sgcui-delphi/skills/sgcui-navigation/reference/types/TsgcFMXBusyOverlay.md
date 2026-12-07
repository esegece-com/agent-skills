# TsgcFMXBusyOverlay

kind: class
unit: sgcNavigation_Busy_FMX

## Properties

| Delphi | Type |
| --- | --- |
| `Controller: TsgcBusyOverlayController (read-only)` | `TsgcBusyOverlayController` |
| `Layer: TsgcFMXBusyLayer (read-only)` | `TsgcFMXBusyLayer` |
| `Message: string` | `string` |
| `Progress: Integer` | `Integer` |
| `Cancelled: Boolean (read-only)` | `Boolean` |
| `Control: TControl` | `TControl` |
| `Animate: Boolean` | `Boolean` |
| `Delay: Integer` | `Integer` |
| `Dim: Boolean` | `Boolean` |
| `ShowCancel: Boolean` | `Boolean` |
| `Theme: TsgcUITheme` | `TsgcUITheme` |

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
function IsBusy: Boolean;
function Run(const aWork: TsgcBusyWorkProc; const aMessage: string = ''): Boolean;
procedure RunAsync(const aWork: TsgcBusyWorkProc; const aOnDone: TsgcBusyDoneProc; const aMessage: string = '');
```

