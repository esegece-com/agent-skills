# TsgcFMXRibbon

kind: class
unit: sgcToolbar_Ribbon_FMX

## Properties

| Delphi | Type |
| --- | --- |
| `QATMenu: TPopupMenu (read-only)` | `TPopupMenu` |
| `Model: TsgcRibbonModel (read-only)` | [TsgcRibbonModel](./TsgcRibbonModel.md) |
| `Controller: TsgcRibbonController (read-only)` | [TsgcRibbonController](./TsgcRibbonController.md) |
| `QATHost: TControl` | `TControl` |
| `Popup: TsgcFMXRibbonPopup (read-only)` | [TsgcFMXRibbonPopup](./TsgcFMXRibbonPopup.md) |
| `SubPopup: TsgcFMXRibbonPopup (read-only)` | [TsgcFMXRibbonPopup](./TsgcFMXRibbonPopup.md) |
| `InPlaceEdit: TEdit (read-only)` | `TEdit` |
| `EditItem: TsgcRibbonItem (read-only)` | [TsgcRibbonItem](./TsgcRibbonItem.md) |
| `ComboMenu: TPopupMenu (read-only)` | `TPopupMenu` |
| `FormHooked: Boolean (read-only)` | `Boolean` |
| `Tabs: TsgcRibbonTabs` | [TsgcRibbonTabs](./TsgcRibbonTabs.md) |
| `ActiveTab: Integer` | `Integer` |
| `Minimized: Boolean` | `Boolean` |
| `QuickAccess: TsgcRibbonQATItems` | [TsgcRibbonQATItems](./TsgcRibbonQATItems.md) |
| `QATPosition: TsgcRibbonQATPosition` | [TsgcRibbonQATPosition](./TsgcRibbonQATPosition.md) |
| `ShowQAT: Boolean` | `Boolean` |
| `ShowApplicationButton: Boolean` | `Boolean` |
| `ApplicationButtonCaption: string` | `string` |
| `ApplicationMenu: TPopupMenu` | `TPopupMenu` |
| `Backstage: TsgcFMXRibbonBackstage` | [TsgcFMXRibbonBackstage](./TsgcFMXRibbonBackstage.md) |
| `BackstageCommands: TsgcRibbonBackstageCommands` | [TsgcRibbonBackstageCommands](./TsgcRibbonBackstageCommands.md) |
| `Images: TCustomImageList` | `TCustomImageList` |
| `LargeImages: TCustomImageList` | `TCustomImageList` |
| `Theme: TsgcUITheme` | [TsgcUITheme](./TsgcUITheme.md) |
| `AccentColor: TsgcUIColor` | `TsgcUIColor` |
| `WheelChangesTab: Boolean` | `Boolean` |
| `Align` |  |
| `Anchors: TAnchors` | `TAnchors` |
| `CanFocus` |  |
| `Enabled: Boolean` | `Boolean` |
| `HitTest` |  |
| `Margins` |  |
| `MaxFPS: Integer` | `Integer` |
| `Opacity` |  |
| `Position` |  |
| `Size` |  |
| `TabOrder: TTabOrder` | `TTabOrder` |
| `TabStop: Boolean` | `Boolean` |
| `ParentShowHint: Boolean` | `Boolean` |
| `ShowHint: Boolean` | `Boolean` |
| `Visible: Boolean` | `Boolean` |
| `Width` |  |
| `FrameCount: Cardinal (read-only)` | `Cardinal` |
| `OverlayFrameCount: Cardinal (read-only)` | `Cardinal` |
| `BiDiMode: TBiDiMode` | `TBiDiMode` |
| `ParentBiDiMode: Boolean` | `Boolean` |
| `AccessibleName: string` | `string` |
| `AccessibleDescription: string` | `string` |

## Events

| Delphi | Type |
| --- | --- |
| `OnItemClick: TsgcRibbonItemEvent` | [TsgcRibbonItemEvent](./TsgcRibbonItemEvent.md) |
| `OnGalleryItemClick: TsgcRibbonGalleryItemEvent` | [TsgcRibbonGalleryItemEvent](./TsgcRibbonGalleryItemEvent.md) |
| `OnDialogLauncherClick: TsgcRibbonGroupEvent` | [TsgcRibbonGroupEvent](./TsgcRibbonGroupEvent.md) |
| `OnTabChange: TNotifyEvent` | `TNotifyEvent` |
| `OnMinimizedChange: TNotifyEvent` | `TNotifyEvent` |
| `OnQATChange: TNotifyEvent` | `TNotifyEvent` |
| `OnItemTextChange: TsgcRibbonItemEvent` | [TsgcRibbonItemEvent](./TsgcRibbonItemEvent.md) |
| `OnApplicationButtonClick: TNotifyEvent` | `TNotifyEvent` |
| `OnBackstageCommand: TsgcRibbonBackstageCommandEvent` | [TsgcRibbonBackstageCommandEvent](./TsgcRibbonBackstageCommandEvent.md) |
| `OnEnter: TNotifyEvent` | `TNotifyEvent` |
| `OnExit: TNotifyEvent` | `TNotifyEvent` |
| `OnResize: TNotifyEvent` | `TNotifyEvent` |

## Methods

```pascal
procedure SetBounds(X, Y, aWidth, aHeight: Single);
procedure InitiateAction;
function CommandCount: Integer;
function GetCommand(aIndex: Integer; var aInfo: TsgcUICommandInfo): Boolean;
function GetCommandImage(aIndex: Integer; out aImage: TsgcUIImage): Boolean;
function ExecuteCommand(aIndex: Integer): Boolean;
procedure UpdateCommands;
function HandleFormKey(var Key: Word; var KeyChar: WideChar; Shift: TShiftState): Boolean;
function HandleFormKeyUp(var Key: Word; var KeyChar: WideChar; Shift: TShiftState): Boolean;
function HitAt(X, Y: Single): TsgcRibbonHit;
procedure ClosePopups;
procedure ShowBackstage;
procedure HideBackstage;
function BuildQATMenu(aItem: TsgcRibbonItem): TPopupMenu;
function SaveLayout: string;
procedure LoadLayout(const aJSON: string);
procedure SaveLayoutToFile(const aFileName: string);
procedure LoadLayoutFromFile(const aFileName: string);
procedure SaveLayoutToStream(aStream: TStream);
procedure LoadLayoutFromStream(aStream: TStream);
procedure EndEdit(aCommit: Boolean);
class function DetectPixelOrder(var aData: TBitmapData): TsgcUIFMXPixelOrder;
class procedure CopyToBitmapData(aRasterizer: TsgcUIRasterizer; var aData: TBitmapData);
procedure ContentChanged;
procedure OverlayChanged;
function ResolvedBiDiMode: TBiDiMode;
function LogicalPoint(X, Y: Single): TPointF;
function GetAccRoot: TsgcUIAccElement;
```

