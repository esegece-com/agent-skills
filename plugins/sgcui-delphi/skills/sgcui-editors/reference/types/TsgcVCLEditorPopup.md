# TsgcVCLEditorPopup

kind: class
unit: sgcEditors_VCL

## Properties

| Delphi | Type |
| --- | --- |
| `IsOpen: Boolean (read-only)` | `Boolean` |
| `Editor: TsgcVCLCustomEditor (read-only)` | [TsgcVCLCustomEditor](./TsgcVCLCustomEditor.md) |
| `Model: TsgcEditorModel` | [TsgcEditorModel](./TsgcEditorModel.md) |
| `PPI: Integer (read-only)` | `Integer` |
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
| `OnModelChange: TsgcEditorModelChangeEvent` | [TsgcEditorModelChangeEvent](./TsgcEditorModelChangeEvent.md) |

## Methods

```pascal
class function CalcBounds(const aAnchor, aWorkArea: TRect; aWidth, aHeight: Integer; aAlignRight: Boolean = False): TRect;
procedure Popup(const aAnchor: TRect; aWidth, aHeight: Integer);
procedure ClosePopup;
procedure ContentChanged;
procedure OverlayChanged;
function ClientToLogical(const aPoint: TPoint): TPoint;
function LogicalToClient(const aRect: TRect): TRect;
function GetAccRoot: TsgcUIAccElement;
```

