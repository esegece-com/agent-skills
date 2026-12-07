# TsgcFMXRibbon

unit: sgcToolbar_Ribbon_FMX

Add `sgcToolbar_Ribbon_FMX` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcToolbar_Ribbon_FMX

**TsgcFMXRibbon** is the FireMonkey ribbon, Delphi XE6 and later, with the same properties and events as TsgcVCLRibbon. Images and LargeImages are FireMonkey image lists (XE8 and later). Popups are FireMonkey TPopup controls and the in-place editor is a TEdit.

The Ribbon is not part of the Community edition (SGC_TOOLBAR_ADVANCED): its units compile empty and the ribbon components are not registered. In .NET the Community packages have no ribbon classes. See Editions.

### Keyboard and platforms

- KeyTips work on the desktop only (Windows, macOS, Linux). In Loaded the ribbon chains the OnKeyDown and OnKeyUp events of its form and restores them when it is destroyed. If the form assigns OnKeyDown later, call **HandleFormKey** and **HandleFormKeyUp** yourself.
- iOS and Android have no KeyTips and no hover. Touch works, and a long press is the secondary button, which opens the QAT menu. The ribbon is desktop first: on tablets and phones the minimized mode is advised.
- Accessibility is provided through UI Automation on Windows.

### Height

The height is forced from **Model.PreferredHeight**: 158 logical pixels with the QAT row, 132 without it and 52 when minimized (QAT and tab rows), multiplied by the scale of the monitor. Any other height is ignored.

### Example

```pascal
uses
  System.Classes, System.SysUtils, FMX.Forms, FMX.Types,
  sgcUICore_Theme, sgcToolbar_Ribbon_Model, sgcToolbar_Ribbon_FMX;

procedure TMainForm.FormCreate(Sender: TObject);
var
  oTab: TsgcRibbonTab;
  oGroup: TsgcRibbonGroup;
  oItem: TsgcRibbonItem;
begin
  Ribbon := TsgcFMXRibbon.Create(Self);
  Ribbon.Parent := Self;
  Ribbon.Align := TAlignLayout.Top;
  Ribbon.Images := ImageList1;       // multi-resolution TImageList
  oTab := Ribbon.Tabs.Add;
  oTab.Caption := 'Home';
  oGroup := oTab.Groups.Add;
  oGroup.Caption := 'Clipboard';
  oItem := oGroup.Items.Add;
  oItem.Name := 'Paste';
  oItem.Caption := 'Paste';
  oItem.ImageIndex := 0;
end;

// only when the form OnKeyDown is assigned after the ribbon was loaded
procedure TMainForm.FormKeyDown(Sender: TObject; var Key: Word;
  var KeyChar: WideChar; Shift: TShiftState);
begin
  if Ribbon.HandleFormKey(Key, KeyChar, Shift) then
    Exit;
  // the keys of the form
end;

procedure TMainForm.FormKeyUp(Sender: TObject; var Key: Word;
  var KeyChar: WideChar; Shift: TShiftState);
begin
  Ribbon.HandleFormKeyUp(Key, KeyChar, Shift);
end;
```

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `QATMenu: TPopupMenu (read-only)` | `TPopupMenu` | `__property TPopupMenu * QATMenu /* read-only */;` | The QAT customize menu, nil before the first one. |
| `Model: TsgcRibbonModel (read-only)` | [TsgcRibbonModel](../types/TsgcRibbonModel.md) | `__property TsgcRibbonModel * Model /* read-only */;` | The model of the ribbon. See TsgcRibbonModel. |
| `Controller: TsgcRibbonController (read-only)` | [TsgcRibbonController](../types/TsgcRibbonController.md) | `__property TsgcRibbonController * Controller /* read-only */;` | The neutral input state machine (KeyTip mode, hot, pressed and focused element). |
| `QATHost: TControl` | `TControl` | `__property TControl * QATHost;` | The control that shows the QAT outside the ribbon, set by TsgcFMXRibbonForm to its title bar QAT. While it is assigned and the QAT is above, the ribbon lays the QAT out in the rectangle of the host (Model.QATExternalRect), does not reserve the QAT row and repaints the host with itself. Used by the ribbon form, you do not set it yourself. |
| `Popup: TsgcFMXRibbonPopup (read-only)` | [TsgcFMXRibbonPopup](../types/TsgcFMXRibbonPopup.md) | `__property TsgcFMXRibbonPopup * Popup /* read-only */;` | The first and the second level popup, nil until used. |
| `SubPopup: TsgcFMXRibbonPopup (read-only)` | [TsgcFMXRibbonPopup](../types/TsgcFMXRibbonPopup.md) | `__property TsgcFMXRibbonPopup * SubPopup /* read-only */;` | The first and the second level popup, nil until used. |
| `InPlaceEdit: TEdit (read-only)` | `TEdit` | `__property TEdit * InPlaceEdit /* read-only */;` | The in-place editor and the item it edits. |
| `EditItem: TsgcRibbonItem (read-only)` | [TsgcRibbonItem](../types/TsgcRibbonItem.md) | `__property TsgcRibbonItem * EditItem /* read-only */;` | The in-place editor and the item it edits. |
| `ComboMenu: TPopupMenu (read-only)` | `TPopupMenu` | `__property TPopupMenu * ComboMenu /* read-only */;` | The list of a read only combo box, rebuilt on every show. |
| `FormHooked: Boolean (read-only)` | `Boolean` | `__property bool FormHooked /* read-only */;` | True while the key events of the form are chained. |
| `Tabs: TsgcRibbonTabs` | [TsgcRibbonTabs](../types/TsgcRibbonTabs.md) | `__property TsgcRibbonTabs * Tabs;` | The tabs, in display order. See TsgcRibbonTab. |
| `ActiveTab: Integer` | `Integer` | `__property int ActiveTab;` | Index of the selected tab. Default 0. A hidden tab is skipped and the first visible tab is shown. |
| `Minimized: Boolean` | `Boolean` | `__property bool Minimized;` | Shows only the QAT and the tab row. Default False. See Minimize. |
| `QuickAccess: TsgcRibbonQATItems` | [TsgcRibbonQATItems](../types/TsgcRibbonQATItems.md) | `__property TsgcRibbonQATItems * QuickAccess;` | The items of the Quick Access Toolbar, by item Name. See Quick Access Toolbar. |
| `QATPosition: TsgcRibbonQATPosition` | [TsgcRibbonQATPosition](../types/TsgcRibbonQATPosition.md) | `__property TsgcRibbonQATPosition QATPosition;` | rqpAbove (default) or rqpBelow the ribbon. |
| `ShowQAT: Boolean` | `Boolean` | `__property bool ShowQAT;` | Shows the Quick Access Toolbar row. Default True. |
| `ShowApplicationButton: Boolean` | `Boolean` | `__property bool ShowApplicationButton;` | Shows the application button at the left of the tab row. Default True. |
| `ApplicationButtonCaption: string` | `string` | `__property UnicodeString ApplicationButtonCaption;` | Caption of the application button. Default 'File'. |
| `ApplicationMenu: TPopupMenu` | `TPopupMenu` | `__property TPopupMenu * ApplicationMenu;` | Shown below the application button when the ribbon has no backstage commands and no backstage pages. |
| `Backstage: TsgcFMXRibbonBackstage` | [TsgcFMXRibbonBackstage](../types/TsgcFMXRibbonBackstage.md) | `__property TsgcFMXRibbonBackstage * Backstage;` | The backstage shown by the application button. See TsgcFMXRibbonBackstage. |
| `BackstageCommands: TsgcRibbonBackstageCommands` | [TsgcRibbonBackstageCommands](../types/TsgcRibbonBackstageCommands.md) | `__property TsgcRibbonBackstageCommands * BackstageCommands;` | The commands of the left strip of the backstage. See Backstage. |
| `Images: TCustomImageList` | `TCustomImageList` | `__property TCustomImageList * Images;` | Small images (16 x 16) of ImageIndex. A multi-resolution image list gives sharp icons at every scale. |
| `LargeImages: TCustomImageList` | `TCustomImageList` | `__property TCustomImageList * LargeImages;` | Large images (32 x 32) of LargeImageIndex and of the gallery cells. Without it the large icons are scaled up from Images. See Images. |
| `Theme: TsgcUITheme` | [TsgcUITheme](../types/TsgcUITheme.md) | `__property TsgcUITheme Theme;` | utDefault (default, follows the application theme), utLight, utDark, utHighContrast or utCustom. See Themes. |
| `AccentColor: TsgcUIColor` | `TsgcUIColor` | `__property TsgcUIColor AccentColor;` | Colour of the application button, the selected tab underline and the focus ring, as $AARRGGBB. 0 (default) uses the accent of the theme. |
| `WheelChangesTab: Boolean` | `Boolean` | `__property bool WheelChangesTab;` | The mouse wheel over the tab row selects the previous or the next tab. Default True. |
| `Align` |  | `__property Align;` |  |
| `Anchors: TAnchors` | `TAnchors` | `__property TAnchors Anchors;` |  |
| `CanFocus` |  | `__property CanFocus;` |  |
| `Enabled: Boolean` | `Boolean` | `__property bool Enabled;` |  |
| `HitTest` |  | `__property HitTest;` |  |
| `Margins` |  | `__property Margins;` |  |
| `MaxFPS: Integer` | `Integer` | `__property int MaxFPS;` |  |
| `Opacity` |  | `__property Opacity;` |  |
| `Position` |  | `__property Position;` |  |
| `Size` |  | `__property Size;` |  |
| `TabOrder: TTabOrder` | `TTabOrder` | `__property TTabOrder TabOrder;` |  |
| `TabStop: Boolean` | `Boolean` | `__property bool TabStop;` |  |
| `ParentShowHint: Boolean` | `Boolean` | `__property bool ParentShowHint;` |  |
| `ShowHint: Boolean` | `Boolean` | `__property bool ShowHint;` |  |
| `Visible: Boolean` | `Boolean` | `__property bool Visible;` |  |
| `Width` |  | `__property Width;` |  |
| `FrameCount: Cardinal (read-only)` | `Cardinal` | `__property unsigned int FrameCount /* read-only */;` |  |
| `OverlayFrameCount: Cardinal (read-only)` | `Cardinal` | `__property unsigned int OverlayFrameCount /* read-only */;` |  |
| `BiDiMode: TBiDiMode` | `TBiDiMode` | `__property TBiDiMode BiDiMode;` |  |
| `ParentBiDiMode: Boolean` | `Boolean` | `__property bool ParentBiDiMode;` |  |
| `AccessibleName: string` | `string` | `__property UnicodeString AccessibleName;` |  |
| `AccessibleDescription: string` | `string` | `__property UnicodeString AccessibleDescription;` |  |

## Events

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `OnItemClick: TsgcRibbonItemEvent` | [TsgcRibbonItemEvent](../types/TsgcRibbonItemEvent.md) | `__property TsgcRibbonItemEvent OnItemClick;` | An item is activated by the mouse, the keyboard, a KeyTip or the QAT. It fires after the OnClick of the item (or its Action). A toggle or check box has already changed Down. |
| `OnGalleryItemClick: TsgcRibbonGalleryItemEvent` | [TsgcRibbonGalleryItemEvent](../types/TsgcRibbonGalleryItemEvent.md) | `__property TsgcRibbonGalleryItemEvent OnGalleryItemClick;` | A gallery cell is chosen, inline or in the dropdown. aIndex is the gallery item index. |
| `OnDialogLauncherClick: TsgcRibbonGroupEvent` | [TsgcRibbonGroupEvent](../types/TsgcRibbonGroupEvent.md) | `__property TsgcRibbonGroupEvent OnDialogLauncherClick;` | The dialog launcher of a group (ShowDialogLauncher) is clicked. |
| `OnTabChange: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnTabChange;` | ActiveTab changes. |
| `OnMinimizedChange: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnMinimizedChange;` | Minimized changes. |
| `OnQATChange: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnQATChange;` | The user adds or removes a QAT item or moves the QAT. |
| `OnItemTextChange: TsgcRibbonItemEvent` | [TsgcRibbonItemEvent](../types/TsgcRibbonItemEvent.md) | `__property TsgcRibbonItemEvent OnItemTextChange;` | The in-place editor of an edit or editable combo box commits its Text (Enter or focus loss; Esc cancels). |
| `OnApplicationButtonClick: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnApplicationButtonClick;` | The application button is clicked. |
| `OnBackstageCommand: TsgcRibbonBackstageCommandEvent` | [TsgcRibbonBackstageCommandEvent](../types/TsgcRibbonBackstageCommandEvent.md) | `__property TsgcRibbonBackstageCommandEvent OnBackstageCommand;` | An rbkCommand of the backstage is chosen. The backstage closes. |
| `OnEnter: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnEnter;` |  |
| `OnExit: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnExit;` |  |
| `OnResize: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnResize;` |  |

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
procedure EndEdit(aCommit: Boolean);
class function DetectPixelOrder(var aData: TBitmapData): TsgcUIFMXPixelOrder;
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
void __fastcall EndEdit(bool aCommit);
static TsgcUIFMXPixelOrder __fastcall DetectPixelOrder(TBitmapData &aData);
static void __fastcall CopyToBitmapData(TsgcUIRasterizer * aRasterizer, TBitmapData &aData);
void __fastcall ContentChanged();
void __fastcall OverlayChanged();
TBiDiMode __fastcall ResolvedBiDiMode();
TPointF __fastcall LogicalPoint(float X, float Y);
TsgcUIAccElement * __fastcall GetAccRoot();
```

| Methods | Description |
| --- | --- |
| `InitiateAction` | Updates the linked actions; called on idle. |
| `HandleFormKey` | KeyTips for a form whose OnKeyDown is assigned after the ribbon: call it first from the form OnKeyDown. True when the key was used, Key and KeyChar are then cleared. Desktop only, False on iOS and Android. |
| `HandleFormKeyUp` | The release of a bare Alt, from the form OnKeyUp. |
| `HitAt` | The element under a local point. |
| `ClosePopups` | Closes the popup and the in-place editor. |
| `ShowBackstage` | Runs the application button action: the backstage when it has commands or pages, otherwise ApplicationMenu. |
| `HideBackstage` | Runs the application button action: the backstage when it has commands or pages, otherwise ApplicationMenu. |
| `BuildQATMenu` | Fills the QAT customize menu. aItem nil lists the items that have a Name, checked when they are in the QAT; otherwise Add to or Remove from Quick Access Toolbar for aItem. Then Show below (above) the Ribbon and Minimize the Ribbon. |
| `SaveLayout` | The user layout as JSON: minimized, QAT position, active tab and QAT items. Also SaveLayoutToFile, LoadLayoutFromFile, SaveLayoutToStream and LoadLayoutFromStream. See Layout persistence. |
| `LoadLayout` | The user layout as JSON: minimized, QAT position, active tab and QAT items. Also SaveLayoutToFile, LoadLayoutFromFile, SaveLayoutToStream and LoadLayoutFromStream. See Layout persistence. |
| `EndEdit` | Ends the in-place editor; aCommit sets the item Text and fires OnItemTextChange. |

## Method details

### InitiateAction

Updates the linked actions; called on idle.

```pascal
procedure InitiateAction;
```

```cpp
void __fastcall InitiateAction();
```

### HandleFormKey

KeyTips for a form whose OnKeyDown is assigned after the ribbon: call it first from the form OnKeyDown. True when the key was used, Key and KeyChar are then cleared. Desktop only, False on iOS and Android.

```pascal
function HandleFormKey(var Key: Word; var KeyChar: WideChar; Shift: TShiftState): Boolean;
```

```cpp
bool __fastcall HandleFormKey(unsigned short &Key, wchar_t &KeyChar, TShiftState Shift);
```

### HandleFormKeyUp

The release of a bare Alt, from the form OnKeyUp.

```pascal
function HandleFormKeyUp(var Key: Word; var KeyChar: WideChar; Shift: TShiftState): Boolean;
```

```cpp
bool __fastcall HandleFormKeyUp(unsigned short &Key, wchar_t &KeyChar, TShiftState Shift);
```

### HitAt

The element under a local point.

```pascal
function HitAt(X, Y: Single): TsgcRibbonHit;
```

```cpp
TsgcRibbonHit __fastcall HitAt(float X, float Y);
```

### ClosePopups

Closes the popup and the in-place editor.

```pascal
procedure ClosePopups;
```

```cpp
void __fastcall ClosePopups();
```

### ShowBackstage

Runs the application button action: the backstage when it has commands or pages, otherwise ApplicationMenu.

```pascal
procedure ShowBackstage;
```

```cpp
void __fastcall ShowBackstage();
```

### HideBackstage

Runs the application button action: the backstage when it has commands or pages, otherwise ApplicationMenu.

```pascal
procedure HideBackstage;
```

```cpp
void __fastcall HideBackstage();
```

### BuildQATMenu

Fills the QAT customize menu. aItem nil lists the items that have a Name, checked when they are in the QAT; otherwise Add to or Remove from Quick Access Toolbar for aItem. Then Show below (above) the Ribbon and Minimize the Ribbon.

```pascal
function BuildQATMenu(aItem: TsgcRibbonItem): TPopupMenu;
```

```cpp
TPopupMenu * __fastcall BuildQATMenu(TsgcRibbonItem * aItem);
```

### SaveLayout

The user layout as JSON: minimized, QAT position, active tab and QAT items. Also SaveLayoutToFile, LoadLayoutFromFile, SaveLayoutToStream and LoadLayoutFromStream. See Layout persistence.

```pascal
function SaveLayout: string;
```

```cpp
UnicodeString __fastcall SaveLayout();
```

### LoadLayout

The user layout as JSON: minimized, QAT position, active tab and QAT items. Also SaveLayoutToFile, LoadLayoutFromFile, SaveLayoutToStream and LoadLayoutFromStream. See Layout persistence.

```pascal
procedure LoadLayout(const aJSON: string);
```

```cpp
void __fastcall LoadLayout(const UnicodeString aJSON);
```

### EndEdit

Ends the in-place editor; aCommit sets the item Text and fires OnItemTextChange.

```pascal
procedure EndEdit(aCommit: Boolean);
```

```cpp
void __fastcall EndEdit(bool aCommit);
```

