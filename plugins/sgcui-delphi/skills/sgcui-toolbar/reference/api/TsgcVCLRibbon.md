# TsgcVCLRibbon

unit: sgcToolbar_Ribbon_VCL

Add `sgcToolbar_Ribbon_VCL` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `QATMenu: TPopupMenu (read-only)` | `TPopupMenu` | `__property TPopupMenu * QATMenu /* read-only */;` |
| `Model: TsgcRibbonModel (read-only)` | [TsgcRibbonModel](../types/TsgcRibbonModel.md) | `__property TsgcRibbonModel * Model /* read-only */;` |
| `Controller: TsgcRibbonController (read-only)` | [TsgcRibbonController](../types/TsgcRibbonController.md) | `__property TsgcRibbonController * Controller /* read-only */;` |
| `Popup: TsgcVCLRibbonPopup (read-only)` | [TsgcVCLRibbonPopup](../types/TsgcVCLRibbonPopup.md) | `__property TsgcVCLRibbonPopup * Popup /* read-only */;` |
| `Editor: TsgcVCLRibbonEdit (read-only)` | [TsgcVCLRibbonEdit](../types/TsgcVCLRibbonEdit.md) | `__property TsgcVCLRibbonEdit * Editor /* read-only */;` |
| `Editing: Boolean (read-only)` | `Boolean` | `__property bool Editing /* read-only */;` |
| `FormHook: TsgcVCLRibbonFormHook (read-only)` | [TsgcVCLRibbonFormHook](../types/TsgcVCLRibbonFormHook.md) | `__property TsgcVCLRibbonFormHook * FormHook /* read-only */;` |
| `Tabs: TsgcRibbonTabs` | [TsgcRibbonTabs](../types/TsgcRibbonTabs.md) | `__property TsgcRibbonTabs * Tabs;` |
| `ActiveTab: Integer` | `Integer` | `__property int ActiveTab;` |
| `Minimized: Boolean` | `Boolean` | `__property bool Minimized;` |
| `QuickAccess: TsgcRibbonQATItems` | [TsgcRibbonQATItems](../types/TsgcRibbonQATItems.md) | `__property TsgcRibbonQATItems * QuickAccess;` |
| `QATPosition: TsgcRibbonQATPosition` | [TsgcRibbonQATPosition](../types/TsgcRibbonQATPosition.md) | `__property TsgcRibbonQATPosition QATPosition;` |
| `ShowQAT: Boolean` | `Boolean` | `__property bool ShowQAT;` |
| `ShowApplicationButton: Boolean` | `Boolean` | `__property bool ShowApplicationButton;` |
| `ApplicationButtonCaption: string` | `string` | `__property UnicodeString ApplicationButtonCaption;` |
| `ApplicationMenu: TPopupMenu` | `TPopupMenu` | `__property TPopupMenu * ApplicationMenu;` |
| `Backstage: TsgcVCLRibbonBackstage` | [TsgcVCLRibbonBackstage](../types/TsgcVCLRibbonBackstage.md) | `__property TsgcVCLRibbonBackstage * Backstage;` |
| `BackstageCommands: TsgcRibbonBackstageCommands` | [TsgcRibbonBackstageCommands](../types/TsgcRibbonBackstageCommands.md) | `__property TsgcRibbonBackstageCommands * BackstageCommands;` |
| `Images: TCustomImageList` | `TCustomImageList` | `__property TCustomImageList * Images;` |
| `LargeImages: TCustomImageList` | `TCustomImageList` | `__property TCustomImageList * LargeImages;` |
| `Theme: TsgcUITheme` | [TsgcUITheme](../types/TsgcUITheme.md) | `__property TsgcUITheme Theme;` |
| `AccentColor: TsgcUIColor` | `TsgcUIColor` | `__property TsgcUIColor AccentColor;` |
| `WheelChangesTab: Boolean` | `Boolean` | `__property bool WheelChangesTab;` |
| `Align` |  | `__property Align;` |
| `Anchors: TAnchors` | `TAnchors` | `__property TAnchors Anchors;` |
| `Constraints: TSizeConstraints` | `TSizeConstraints` | `__property TSizeConstraints * Constraints;` |
| `Enabled: Boolean` | `Boolean` | `__property bool Enabled;` |
| `MaxFPS: Integer` | `Integer` | `__property int MaxFPS;` |
| `ParentShowHint: Boolean` | `Boolean` | `__property bool ParentShowHint;` |
| `PopupMenu` |  | `__property PopupMenu;` |
| `ShowHint: Boolean` | `Boolean` | `__property bool ShowHint;` |
| `TabOrder: TTabOrder` | `TTabOrder` | `__property TTabOrder TabOrder;` |
| `TabStop: Boolean` | `Boolean` | `__property bool TabStop;` |
| `Visible: Boolean` | `Boolean` | `__property bool Visible;` |
| `FrameCount: Cardinal (read-only)` | `Cardinal` | `__property unsigned int FrameCount /* read-only */;` |
| `OverlayFrameCount: Cardinal (read-only)` | `Cardinal` | `__property unsigned int OverlayFrameCount /* read-only */;` |
| `BiDiMode: TBiDiMode` | `TBiDiMode` | `__property TBiDiMode BiDiMode;` |
| `ParentBiDiMode: Boolean` | `Boolean` | `__property bool ParentBiDiMode;` |
| `AccessibleName: string` | `string` | `__property UnicodeString AccessibleName;` |
| `AccessibleDescription: string` | `string` | `__property UnicodeString AccessibleDescription;` |

## Events

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `OnContextPopup: TContextPopupEvent` | `TContextPopupEvent` | `__property TContextPopupEvent OnContextPopup;` |
| `OnEnter: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnEnter;` |
| `OnExit: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnExit;` |
| `OnMouseDown: TMouseEvent` | `TMouseEvent` | `__property TMouseEvent OnMouseDown;` |
| `OnMouseMove: TMouseMoveEvent` | `TMouseMoveEvent` | `__property TMouseMoveEvent OnMouseMove;` |
| `OnMouseUp: TMouseEvent` | `TMouseEvent` | `__property TMouseEvent OnMouseUp;` |
| `OnResize: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnResize;` |
| `OnItemClick: TsgcRibbonItemEvent` | [TsgcRibbonItemEvent](../types/TsgcRibbonItemEvent.md) | `__property TsgcRibbonItemEvent OnItemClick;` |
| `OnGalleryItemClick: TsgcRibbonGalleryItemEvent` | [TsgcRibbonGalleryItemEvent](../types/TsgcRibbonGalleryItemEvent.md) | `__property TsgcRibbonGalleryItemEvent OnGalleryItemClick;` |
| `OnDialogLauncherClick: TsgcRibbonGroupEvent` | [TsgcRibbonGroupEvent](../types/TsgcRibbonGroupEvent.md) | `__property TsgcRibbonGroupEvent OnDialogLauncherClick;` |
| `OnTabChange: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnTabChange;` |
| `OnMinimizedChange: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnMinimizedChange;` |
| `OnQATChange: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnQATChange;` |
| `OnItemTextChange: TsgcRibbonItemEvent` | [TsgcRibbonItemEvent](../types/TsgcRibbonItemEvent.md) | `__property TsgcRibbonItemEvent OnItemTextChange;` |
| `OnApplicationButtonClick: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnApplicationButtonClick;` |
| `OnBackstageCommand: TsgcRibbonBackstageCommandEvent` | [TsgcRibbonBackstageCommandEvent](../types/TsgcRibbonBackstageCommandEvent.md) | `__property TsgcRibbonBackstageCommandEvent OnBackstageCommand;` |

## Methods

Delphi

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

C++Builder

```cpp
void __fastcall SetBounds(int ALeft, int ATop, int aWidth, int aHeight);
void __fastcall InitiateAction();
int __fastcall CommandCount();
bool __fastcall GetCommand(int aIndex, TsgcUICommandInfo &aInfo);
bool __fastcall GetCommandImage(int aIndex, TsgcUIImage &aImage);
bool __fastcall ExecuteCommand(int aIndex);
void __fastcall UpdateCommands();
TsgcRibbonHit __fastcall HitAtPos(int X, int Y);
void __fastcall ClosePopups();
void __fastcall EndEdit(bool aCommit);
void __fastcall ShowBackstage();
void __fastcall HideBackstage();
TPopupMenu * __fastcall BuildQATMenu(TsgcRibbonItem * aItem);
UnicodeString __fastcall SaveLayout();
void __fastcall LoadLayout(const UnicodeString aJSON);
void __fastcall SaveLayoutToFile(const UnicodeString aFileName);
void __fastcall LoadLayoutFromFile(const UnicodeString aFileName);
void __fastcall SaveLayoutToStream(TStream * aStream);
void __fastcall LoadLayoutFromStream(TStream * aStream);
void __fastcall ContentChanged();
void __fastcall OverlayChanged();
TPoint __fastcall ClientToLogical(const TPoint &aPoint);
TRect __fastcall LogicalToClient(const TRect &aRect);
TsgcUIAccElement * __fastcall GetAccRoot();
```

