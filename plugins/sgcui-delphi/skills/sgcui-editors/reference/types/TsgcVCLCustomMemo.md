# TsgcVCLCustomMemo

kind: class
unit: sgcEditors_VCL_Memo

## Properties

| Delphi | Type |
| --- | --- |
| `MemoModel: TsgcMemoModel (read-only)` | `TsgcMemoModel` |
| `InnerMemo: TsgcVCLEditorInnerMemo (read-only)` | `TsgcVCLEditorInnerMemo` |
| `DroppedDown: Boolean` | `Boolean` |
| `FormatSettings: TFormatSettings` | `TFormatSettings` |
| `Model: TsgcEditorModel (read-only)` | `TsgcEditorModel` |
| `InnerEdit: TsgcVCLEditorInnerEdit (read-only)` | `TsgcVCLEditorInnerEdit` |
| `Popup: TsgcVCLEditorPopup (read-only)` | `TsgcVCLEditorPopup` |
| `Theme: TsgcUITheme` | `TsgcUITheme` |
| `AccentColor: TsgcUIColor` | `TsgcUIColor` |
| `TextStyle: TsgcUITextStyle` | `TsgcUITextStyle` |
| `ReadOnly: Boolean` | `Boolean` |
| `Align` |  |
| `Anchors: TAnchors` | `TAnchors` |
| `Constraints: TSizeConstraints` | `TSizeConstraints` |
| `Enabled: Boolean` | `Boolean` |
| `Hint: string` | `string` |
| `ParentShowHint: Boolean` | `Boolean` |
| `PopupMenu` |  |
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
| `OnChange: TNotifyEvent` | `TNotifyEvent` |
| `OnClick: TNotifyEvent` | `TNotifyEvent` |
| `OnEnter: TNotifyEvent` | `TNotifyEvent` |
| `OnExit: TNotifyEvent` | `TNotifyEvent` |
| `OnKeyDown: TKeyEvent` | `TKeyEvent` |
| `OnKeyPress: TKeyPressEvent` | `TKeyPressEvent` |
| `OnKeyUp: TKeyEvent` | `TKeyEvent` |
| `OnMouseDown: TMouseEvent` | `TMouseEvent` |
| `OnMouseMove: TMouseMoveEvent` | `TMouseMoveEvent` |
| `OnMouseUp: TMouseEvent` | `TMouseEvent` |

## Methods

```pascal
procedure SetBounds(aLeft, aTop, aWidth, aHeight: Integer);
procedure GetChildren(Proc: TGetChildProc; Root: TComponent);
function Focused: Boolean;
procedure DropDown;
procedure CloseUp(aAccept: Boolean);
function ValidationCheck(out aMessage: string): Boolean;
procedure ValidationSetState(const aMessage: string; aRequired: Boolean);
function ValidationGetValue: string;
procedure SaveToPNG(aStream: TStream; aScale: Double = 1);
procedure SaveToPNG(const aFileName: string; aScale: Double = 1);
procedure SaveToSVG(aStream: TStream; aScale: Double = 1);
procedure SaveToSVG(const aFileName: string; aScale: Double = 1);
procedure ContentChanged;
procedure OverlayChanged;
function ClientToLogical(const aPoint: TPoint): TPoint;
function LogicalToClient(const aRect: TRect): TRect;
function GetAccRoot: TsgcUIAccElement;
```

