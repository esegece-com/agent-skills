# TsgcVCLNavigationBar

kind: class
unit: sgcNavigation_VCL

## Properties

| Delphi | Type |
| --- | --- |
| `Model: TsgcNavigationModel (read-only)` | [TsgcNavigationModel](./TsgcNavigationModel.md) |
| `ScrollY: Integer (read-only)` | `Integer` |
| `Items: TsgcNavigationItems` | [TsgcNavigationItems](./TsgcNavigationItems.md) |
| `Mode: TsgcNavigationMode` | [TsgcNavigationMode](./TsgcNavigationMode.md) |
| `Collapsed: Boolean` | `Boolean` |
| `ExpandedWidth: Integer` | `Integer` |
| `CollapsedWidth: Integer` | `Integer` |
| `ItemHeight: Integer` | `Integer` |
| `GroupHeight: Integer` | `Integer` |
| `Indent: Integer` | `Integer` |
| `AllowMultiExpand: Boolean` | `Boolean` |
| `SelectedIndex: Integer` | `Integer` |
| `Theme: TsgcUITheme` | [TsgcUITheme](./TsgcUITheme.md) |
| `AccentColor: TsgcUIColor` | `TsgcUIColor` |
| `Images: TCustomImageList` | `TCustomImageList` |
| `Filter: string` | `string` |
| `FilterMode: TsgcNavigationFilterMode` | [TsgcNavigationFilterMode](./TsgcNavigationFilterMode.md) |
| `ShowSearch: Boolean` | `Boolean` |
| `SearchPlaceholder: string` | `string` |
| `AnimateCollapse: Boolean` | `Boolean` |
| `ShowMenuButton: Boolean` | `Boolean` |
| `Align` |  |
| `Anchors: TAnchors` | `TAnchors` |
| `Constraints: TSizeConstraints` | `TSizeConstraints` |
| `Enabled: Boolean` | `Boolean` |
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
| `OnItemClick: TsgcNavigationItemEvent` | [TsgcNavigationItemEvent](./TsgcNavigationItemEvent.md) |
| `OnSelectionChange: TNotifyEvent` | `TNotifyEvent` |
| `OnCollapsedChange: TNotifyEvent` | `TNotifyEvent` |
| `OnClick: TNotifyEvent` | `TNotifyEvent` |
| `OnContextPopup: TContextPopupEvent` | `TContextPopupEvent` |
| `OnEnter: TNotifyEvent` | `TNotifyEvent` |
| `OnExit: TNotifyEvent` | `TNotifyEvent` |
| `OnKeyDown: TKeyEvent` | `TKeyEvent` |
| `OnKeyUp: TKeyEvent` | `TKeyEvent` |
| `OnMouseDown: TMouseEvent` | `TMouseEvent` |
| `OnMouseMove: TMouseMoveEvent` | `TMouseMoveEvent` |
| `OnMouseUp: TMouseEvent` | `TMouseEvent` |
| `OnResize: TNotifyEvent` | `TNotifyEvent` |

## Methods

```pascal
procedure InitiateAction;
function ItemAtPos(X, Y: Integer): Integer;
function ItemAtPos(X, Y: Integer; out aPart: TsgcNavigationPart): Integer;
function ItemRect(aIndex: Integer): TRect;
procedure ScrollIntoView(aIndex: Integer);
function CommandCount: Integer;
function GetCommand(aIndex: Integer; var aInfo: TsgcUICommandInfo): Boolean;
function GetCommandImage(aIndex: Integer; out aImage: TsgcUIImage): Boolean;
function ExecuteCommand(aIndex: Integer): Boolean;
procedure UpdateCommands;
procedure RegisterChanges(aLink: TsgcVCLNavigationBarChangeLink);
procedure UnRegisterChanges(aLink: TsgcVCLNavigationBarChangeLink);
procedure ContentChanged;
procedure OverlayChanged;
function ClientToLogical(const aPoint: TPoint): TPoint;
function LogicalToClient(const aRect: TRect): TRect;
function GetAccRoot: TsgcUIAccElement;
```

