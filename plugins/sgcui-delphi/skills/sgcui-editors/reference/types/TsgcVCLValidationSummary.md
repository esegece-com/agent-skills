# TsgcVCLValidationSummary

kind: class
unit: sgcUICore_Validation_VCL

## Properties

| Delphi | Type |
| --- | --- |
| `Validator: TsgcVCLValidator` | [TsgcVCLValidator](./TsgcVCLValidator.md) |
| `Title: string` | `string` |
| `AutoHide: Boolean` | `Boolean` |
| `Theme: TsgcUITheme` | [TsgcUITheme](./TsgcUITheme.md) |
| `Align` |  |
| `Anchors: TAnchors` | `TAnchors` |
| `Enabled: Boolean` | `Boolean` |
| `Hint: string` | `string` |
| `ShowHint: Boolean` | `Boolean` |
| `TabOrder: TTabOrder` | `TTabOrder` |
| `TabStop: Boolean` | `Boolean` |
| `Visible: Boolean` | `Boolean` |
| `FrameCount: Cardinal (read-only)` | `Cardinal` |
| `OverlayFrameCount: Cardinal (read-only)` | `Cardinal` |
| `MaxFPS: Integer` | `Integer` |
| `BiDiMode: TBiDiMode` | `TBiDiMode` |
| `ParentBiDiMode: Boolean` | `Boolean` |
| `AccessibleName: string` | `string` |
| `AccessibleDescription: string` | `string` |

## Events

| Delphi | Type |
| --- | --- |
| `OnItemClick: TsgcUIValidationItemEvent` | [TsgcUIValidationItemEvent](./TsgcUIValidationItemEvent.md) |

## Methods

```pascal
procedure ContentChanged;
procedure OverlayChanged;
function ClientToLogical(const aPoint: TPoint): TPoint;
function LogicalToClient(const aRect: TRect): TRect;
function GetAccRoot: TsgcUIAccElement;
```

