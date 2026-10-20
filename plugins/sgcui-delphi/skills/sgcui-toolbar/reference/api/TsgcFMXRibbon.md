# TsgcFMXRibbon

unit: sgcToolbar_Ribbon_FMX

Add `sgcToolbar_Ribbon_FMX` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `QATMenu: TPopupMenu (read-only)` | `TPopupMenu` | `__property TPopupMenu * QATMenu /* read-only */;` |
| `Model: TsgcRibbonModel (read-only)` | [TsgcRibbonModel](../types/TsgcRibbonModel.md) | `__property TsgcRibbonModel * Model /* read-only */;` |
| `Controller: TsgcRibbonController (read-only)` | [TsgcRibbonController](../types/TsgcRibbonController.md) | `__property TsgcRibbonController * Controller /* read-only */;` |
| `Popup: TsgcFMXRibbonPopup (read-only)` | [TsgcFMXRibbonPopup](../types/TsgcFMXRibbonPopup.md) | `__property TsgcFMXRibbonPopup * Popup /* read-only */;` |
| `SubPopup: TsgcFMXRibbonPopup (read-only)` | [TsgcFMXRibbonPopup](../types/TsgcFMXRibbonPopup.md) | `__property TsgcFMXRibbonPopup * SubPopup /* read-only */;` |
| `InPlaceEdit: TEdit (read-only)` | `TEdit` | `__property TEdit * InPlaceEdit /* read-only */;` |
| `EditItem: TsgcRibbonItem (read-only)` | [TsgcRibbonItem](../types/TsgcRibbonItem.md) | `__property TsgcRibbonItem * EditItem /* read-only */;` |
| `ComboMenu: TPopupMenu (read-only)` | `TPopupMenu` | `__property TPopupMenu * ComboMenu /* read-only */;` |
| `FormHooked: Boolean (read-only)` | `Boolean` | `__property bool FormHooked /* read-only */;` |
| `Tabs: TsgcRibbonTabs` | [TsgcRibbonTabs](../types/TsgcRibbonTabs.md) | `__property TsgcRibbonTabs * Tabs;` |
| `ActiveTab: Integer` | `Integer` | `__property int ActiveTab;` |
| `Minimized: Boolean` | `Boolean` | `__property bool Minimized;` |
| `QuickAccess: TsgcRibbonQATItems` | [TsgcRibbonQATItems](../types/TsgcRibbonQATItems.md) | `__property TsgcRibbonQATItems * QuickAccess;` |
| `QATPosition: TsgcRibbonQATPosition` | [TsgcRibbonQATPosition](../types/TsgcRibbonQATPosition.md) | `__property TsgcRibbonQATPosition QATPosition;` |
| `ShowQAT: Boolean` | `Boolean` | `__property bool ShowQAT;` |
| `ShowApplicationButton: Boolean` | `Boolean` | `__property bool ShowApplicationButton;` |
| `ApplicationButtonCaption: string` | `string` | `__property UnicodeString ApplicationButtonCaption;` |
| `ApplicationMenu: TPopupMenu` | `TPopupMenu` | `__property TPopupMenu * ApplicationMenu;` |
| `Backstage: TsgcFMXRibbonBackstage` | [TsgcFMXRibbonBackstage](../types/TsgcFMXRibbonBackstage.md) | `__property TsgcFMXRibbonBackstage * Backstage;` |
| `BackstageCommands: TsgcRibbonBackstageCommands` | [TsgcRibbonBackstageCommands](../types/TsgcRibbonBackstageCommands.md) | `__property TsgcRibbonBackstageCommands * BackstageCommands;` |
| `Images: TCustomImageList` | `TCustomImageList` | `__property TCustomImageList * Images;` |
| `LargeImages: TCustomImageList` | `TCustomImageList` | `__property TCustomImageList * LargeImages;` |
| `Theme: TsgcUITheme` | [TsgcUITheme](../types/TsgcUITheme.md) | `__property TsgcUITheme Theme;` |
| `AccentColor: TsgcUIColor` | `TsgcUIColor` | `__property TsgcUIColor AccentColor;` |
| `WheelChangesTab: Boolean` | `Boolean` | `__property bool WheelChangesTab;` |
| `Align` |  | `__property Align;` |
| `Anchors: TAnchors` | `TAnchors` | `__property TAnchors Anchors;` |
| `CanFocus` |  | `__property CanFocus;` |
| `Enabled: Boolean` | `Boolean` | `__property bool Enabled;` |
| `HitTest` |  | `__property HitTest;` |
| `Margins` |  | `__property Margins;` |
| `MaxFPS: Integer` | `Integer` | `__property int MaxFPS;` |
| `Opacity` |  | `__property Opacity;` |
| `Position` |  | `__property Position;` |
| `Size` |  | `__property Size;` |
| `TabOrder: TTabOrder` | `TTabOrder` | `__property TTabOrder TabOrder;` |
| `TabStop: Boolean` | `Boolean` | `__property bool TabStop;` |
| `ParentShowHint: Boolean` | `Boolean` | `__property bool ParentShowHint;` |
| `ShowHint: Boolean` | `Boolean` | `__property bool ShowHint;` |
| `Visible: Boolean` | `Boolean` | `__property bool Visible;` |
| `Width` |  | `__property Width;` |
| `FrameCount: Cardinal (read-only)` | `Cardinal` | `__property unsigned int FrameCount /* read-only */;` |
| `OverlayFrameCount: Cardinal (read-only)` | `Cardinal` | `__property unsigned int OverlayFrameCount /* read-only */;` |
| `BiDiMode: TBiDiMode` | `TBiDiMode` | `__property TBiDiMode BiDiMode;` |
| `ParentBiDiMode: Boolean` | `Boolean` | `__property bool ParentBiDiMode;` |
| `AccessibleName: string` | `string` | `__property UnicodeString AccessibleName;` |
| `AccessibleDescription: string` | `string` | `__property UnicodeString AccessibleDescription;` |

## Events

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `OnItemClick: TsgcRibbonItemEvent` | [TsgcRibbonItemEvent](../types/TsgcRibbonItemEvent.md) | `__property TsgcRibbonItemEvent OnItemClick;` |
| `OnGalleryItemClick: TsgcRibbonGalleryItemEvent` | [TsgcRibbonGalleryItemEvent](../types/TsgcRibbonGalleryItemEvent.md) | `__property TsgcRibbonGalleryItemEvent OnGalleryItemClick;` |
| `OnDialogLauncherClick: TsgcRibbonGroupEvent` | [TsgcRibbonGroupEvent](../types/TsgcRibbonGroupEvent.md) | `__property TsgcRibbonGroupEvent OnDialogLauncherClick;` |
| `OnTabChange: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnTabChange;` |
| `OnMinimizedChange: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnMinimizedChange;` |
| `OnQATChange: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnQATChange;` |
| `OnItemTextChange: TsgcRibbonItemEvent` | [TsgcRibbonItemEvent](../types/TsgcRibbonItemEvent.md) | `__property TsgcRibbonItemEvent OnItemTextChange;` |
| `OnApplicationButtonClick: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnApplicationButtonClick;` |
| `OnBackstageCommand: TsgcRibbonBackstageCommandEvent` | [TsgcRibbonBackstageCommandEvent](../types/TsgcRibbonBackstageCommandEvent.md) | `__property TsgcRibbonBackstageCommandEvent OnBackstageCommand;` |
| `OnEnter: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnEnter;` |
| `OnExit: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnExit;` |
| `OnResize: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnResize;` |

## Methods

Delphi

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
class function DetectPixelOrder(var aData: TBitmapData) : TsgcUIFMXPixelOrder;
class procedure CopyToBitmapData(aRasterizer: TsgcUIRasterizer; var aData: TBitmapData);
procedure ContentChanged;
procedure OverlayChanged;
function ResolvedBiDiMode: TBiDiMode;
function LogicalPoint(X, Y: Single): TPointF;
function GetAccRoot: TsgcUIAccElement;
```

C++Builder

```cpp
void __fastcall SetBounds(float X, float Y, float aWidth, float aHeight);
void __fastcall InitiateAction();
int __fastcall CommandCount();
bool __fastcall GetCommand(int aIndex, TsgcUICommandInfo &aInfo);
bool __fastcall GetCommandImage(int aIndex, TsgcUIImage &aImage);
bool __fastcall ExecuteCommand(int aIndex);
void __fastcall UpdateCommands();
bool __fastcall HandleFormKey(unsigned short &Key, wchar_t &KeyChar, TShiftState Shift);
bool __fastcall HandleFormKeyUp(unsigned short &Key, wchar_t &KeyChar, TShiftState Shift);
TsgcRibbonHit __fastcall HitAt(float X, float Y);
void __fastcall ClosePopups();
void __fastcall ShowBackstage();
void __fastcall HideBackstage();
TPopupMenu * __fastcall BuildQATMenu(TsgcRibbonItem * aItem);
UnicodeString __fastcall SaveLayout();
void __fastcall LoadLayout(const UnicodeString aJSON);
void __fastcall SaveLayoutToFile(const UnicodeString aFileName);
void __fastcall LoadLayoutFromFile(const UnicodeString aFileName);
void __fastcall SaveLayoutToStream(TStream * aStream);
void __fastcall LoadLayoutFromStream(TStream * aStream);
static TsgcUIFMXPixelOrder __fastcall DetectPixelOrder(TBitmapData &aData);
static void __fastcall CopyToBitmapData(TsgcUIRasterizer * aRasterizer, TBitmapData &aData);
void __fastcall ContentChanged();
void __fastcall OverlayChanged();
TBiDiMode __fastcall ResolvedBiDiMode();
TPointF __fastcall LogicalPoint(float X, float Y);
TsgcUIAccElement * __fastcall GetAccRoot();
```

