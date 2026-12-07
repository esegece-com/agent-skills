# TsgcVCLBusyOverlay

kind: class
unit: sgcNavigation_Busy_VCL

## Properties

| Delphi | Type |
| --- | --- |
| `Controller: TsgcBusyOverlayController (read-only)` | [TsgcBusyOverlayController](./TsgcBusyOverlayController.md) |
| `Message: string` | `string` |
| `Progress: Integer` | `Integer` |
| `Cancelled: Boolean (read-only)` | `Boolean` |
| `DimWindow: TsgcVCLBusyDimWindow (read-only)` | [TsgcVCLBusyDimWindow](./TsgcVCLBusyDimWindow.md) |
| `CardWindow: TsgcVCLBusyCardWindow (read-only)` | [TsgcVCLBusyCardWindow](./TsgcVCLBusyCardWindow.md) |
| `Animate: Boolean` | `Boolean` |
| `Control: TWinControl` | `TWinControl` |
| `Delay: Integer` | `Integer` |
| `Dim: Boolean` | `Boolean` |
| `ShowCancel: Boolean` | `Boolean` |
| `Theme: TsgcUITheme` | [TsgcUITheme](./TsgcUITheme.md) |

## Events

| Delphi | Type |
| --- | --- |
| `OnCancel: TNotifyEvent` | `TNotifyEvent` |
| `OnHide: TNotifyEvent` | `TNotifyEvent` |
| `OnShow: TNotifyEvent` | `TNotifyEvent` |

## Methods

```pascal
function BeginBusy(const aMessage: string = ''): Integer;
function EndBusy: Integer;
function IsBusy: Boolean;
function Run(aWork: TsgcBusyWorkEvent; const aMessage: string = ''): Boolean;
function Run(const aWork: TsgcBusyWorkProc; const aMessage: string = ''): Boolean;
```

