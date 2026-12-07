# TsgcVCLRibbon

kind: class
unit: sgcToolbar_Ribbon_VCL

## Properties

| Delphi | Type |
| --- | --- |
| `QATMenu: TPopupMenu (read-only)` | `TPopupMenu` |
| `Model: TsgcRibbonModel (read-only)` | [TsgcRibbonModel](./TsgcRibbonModel.md) |
| `Controller: TsgcRibbonController (read-only)` | [TsgcRibbonController](./TsgcRibbonController.md) |
| `Popup: TsgcVCLRibbonPopup (read-only)` | [TsgcVCLRibbonPopup](./TsgcVCLRibbonPopup.md) |
| `Editor: TsgcVCLRibbonEdit (read-only)` | [TsgcVCLRibbonEdit](./TsgcVCLRibbonEdit.md) |
| `Editing: Boolean (read-only)` | `Boolean` |
| `FormHook: TsgcVCLRibbonFormHook (read-only)` | [TsgcVCLRibbonFormHook](./TsgcVCLRibbonFormHook.md) |
| `QATHost: TControl` | `TControl` |
| `Tabs: TsgcRibbonTabs` | [TsgcRibbonTabs](./TsgcRibbonTabs.md) |
| `ActiveTab: Integer` | `Integer` |
| `Minimized: Boolean` | `Boolean` |
| `QuickAccess: TsgcRibbonQATItems` | [TsgcRibbonQATItems](./TsgcRibbonQATItems.md) |
| `QATPosition: TsgcRibbonQATPosition` | [TsgcRibbonQATPosition](./TsgcRibbonQATPosition.md) |
| `ShowQAT: Boolean` | `Boolean` |
| `ShowApplicationButton: Boolean` | `Boolean` |
| `ApplicationButtonCaption: string` | `string` |
| `ApplicationMenu: TPopupMenu` | `TPopupMenu` |
| `Backstage: TsgcVCLRibbonBackstage` | [TsgcVCLRibbonBackstage](./TsgcVCLRibbonBackstage.md) |
| `BackstageCommands: TsgcRibbonBackstageCommands` | [TsgcRibbonBackstageCommands](./TsgcRibbonBackstageCommands.md) |
| `Images: TCustomImageList` | `TCustomImageList` |
| `LargeImages: TCustomImageList` | `TCustomImageList` |
| `Theme: TsgcUITheme` | [TsgcUITheme](./TsgcUITheme.md) |
| `AccentColor: TsgcUIColor` | `TsgcUIColor` |
| `WheelChangesTab: Boolean` | `Boolean` |
| `Align` |  |
| `Anchors: TAnchors` | `TAnchors` |
| `Constraints: TSizeConstraints` | `TSizeConstraints` |
| `Enabled: Boolean` | `Boolean` |
| `MaxFPS: Integer` | `Integer` |
| `ParentShowHint: Boolean` | `Boolean` |
| `PopupMenu` |  |
| `ShowHint: Boolean` | `Boolean` |
| `TabOrder: TTabOrder` | `TTabOrder` |
| `TabStop: Boolean` | `Boolean` |
| `Visible: Boolean` | `Boolean` |
| `FrameCount: Cardinal (read-only)` | `Cardinal` |
| `OverlayFrameCount: Cardinal (read-only)` | `Cardinal` |
| `BiDiMode: TBiDiMode` | `TBiDiMode` |
| `ParentBiDiMode: Boolean` | `Boolean` |
| `AccessibleName: string` | `string` |
| `AccessibleDescription: string` | `string` |

## Events

| Delphi | Type |
| --- | --- |
| `OnContextPopup: TContextPopupEvent` | `TContextPopupEvent` |
| `OnEnter: TNotifyEvent` | `TNotifyEvent` |
| `OnExit: TNotifyEvent` | `TNotifyEvent` |
| `OnMouseDown: TMouseEvent` | `TMouseEvent` |
| `OnMouseMove: TMouseMoveEvent` | `TMouseMoveEvent` |
| `OnMouseUp: TMouseEvent` | `TMouseEvent` |
| `OnResize: TNotifyEvent` | `TNotifyEvent` |
| `OnItemClick: TsgcRibbonItemEvent` | [TsgcRibbonItemEvent](./TsgcRibbonItemEvent.md) |
| `OnGalleryItemClick: TsgcRibbonGalleryItemEvent` | [TsgcRibbonGalleryItemEvent](./TsgcRibbonGalleryItemEvent.md) |
| `OnDialogLauncherClick: TsgcRibbonGroupEvent` | [TsgcRibbonGroupEvent](./TsgcRibbonGroupEvent.md) |
| `OnTabChange: TNotifyEvent` | `TNotifyEvent` |
| `OnMinimizedChange: TNotifyEvent` | `TNotifyEvent` |
| `OnQATChange: TNotifyEvent` | `TNotifyEvent` |
| `OnItemTextChange: TsgcRibbonItemEvent` | [TsgcRibbonItemEvent](./TsgcRibbonItemEvent.md) |
| `OnApplicationButtonClick: TNotifyEvent` | `TNotifyEvent` |
| `OnBackstageCommand: TsgcRibbonBackstageCommandEvent` | [TsgcRibbonBackstageCommandEvent](./TsgcRibbonBackstageCommandEvent.md) |

## Methods

```pascal
procedure SetBounds(ALeft, ATop, aWidth, aHeight: Integer);
procedure InitiateAction;
function CommandCount: Integer;
function GetCommand(aIndex: Integer; var aInfo: TsgcUICommandInfo): Boolean;
function GetCommandImage(aIndex: Integer; out aImage: TsgcUIImage): Boolean;
function ExecuteCommand(aIndex: Integer): Boolean;
procedure UpdateCommands;
function HitAtPos(X, Y: Integer): TsgcRibbonHit;
procedure ClosePopups;
procedure EndEdit(aCommit: Boolean);
procedure ShowBackstage;
procedure HideBackstage;
function BuildQATMenu(aItem: TsgcRibbonItem): TPopupMenu;
function SaveLayout: string;
procedure LoadLayout(const aJSON: string);
procedure SaveLayoutToFile(const aFileName: string);
procedure LoadLayoutFromFile(const aFileName: string);
procedure SaveLayoutToStream(aStream: TStream);
procedure LoadLayoutFromStream(aStream: TStream);
procedure ContentChanged;
procedure OverlayChanged;
function ClientToLogical(const aPoint: TPoint): TPoint;
function LogicalToClient(const aRect: TRect): TRect;
function GetAccRoot: TsgcUIAccElement;
```

