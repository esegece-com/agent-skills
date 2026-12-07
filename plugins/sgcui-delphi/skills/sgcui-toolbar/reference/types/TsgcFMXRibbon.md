# TsgcFMXRibbon

kind: class
unit: sgcToolbar_Ribbon_FMX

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

| Delphi | Type | Description |
| --- | --- | --- |
| `QATMenu: TPopupMenu (read-only)` | `TPopupMenu` | The QAT customize menu, nil before the first one. |
| `Model: TsgcRibbonModel (read-only)` | [TsgcRibbonModel](./TsgcRibbonModel.md) | The model of the ribbon. See TsgcRibbonModel. |
| `Controller: TsgcRibbonController (read-only)` | [TsgcRibbonController](./TsgcRibbonController.md) | The neutral input state machine (KeyTip mode, hot, pressed and focused element). |
| `QATHost: TControl` | `TControl` | The control that shows the QAT outside the ribbon, set by TsgcFMXRibbonForm to its title bar QAT. While it is assigned and the QAT is above, the ribbon lays the QAT out in the rectangle of the host (Model.QATExternalRect), does not reserve the QAT row and repaints the host with itself. Used by the ribbon form, you do not set it yourself. |
| `Popup: TsgcFMXRibbonPopup (read-only)` | [TsgcFMXRibbonPopup](./TsgcFMXRibbonPopup.md) | The first and the second level popup, nil until used. |
| `SubPopup: TsgcFMXRibbonPopup (read-only)` | [TsgcFMXRibbonPopup](./TsgcFMXRibbonPopup.md) | The first and the second level popup, nil until used. |
| `InPlaceEdit: TEdit (read-only)` | `TEdit` | The in-place editor and the item it edits. |
| `EditItem: TsgcRibbonItem (read-only)` | [TsgcRibbonItem](./TsgcRibbonItem.md) | The in-place editor and the item it edits. |
| `ComboMenu: TPopupMenu (read-only)` | `TPopupMenu` | The list of a read only combo box, rebuilt on every show. |
| `FormHooked: Boolean (read-only)` | `Boolean` | True while the key events of the form are chained. |
| `Tabs: TsgcRibbonTabs` | [TsgcRibbonTabs](./TsgcRibbonTabs.md) | The tabs, in display order. See TsgcRibbonTab. |
| `ActiveTab: Integer` | `Integer` | Index of the selected tab. Default 0. A hidden tab is skipped and the first visible tab is shown. |
| `Minimized: Boolean` | `Boolean` | Shows only the QAT and the tab row. Default False. See Minimize. |
| `QuickAccess: TsgcRibbonQATItems` | [TsgcRibbonQATItems](./TsgcRibbonQATItems.md) | The items of the Quick Access Toolbar, by item Name. See Quick Access Toolbar. |
| `QATPosition: TsgcRibbonQATPosition` | [TsgcRibbonQATPosition](./TsgcRibbonQATPosition.md) | rqpAbove (default) or rqpBelow the ribbon. |
| `ShowQAT: Boolean` | `Boolean` | Shows the Quick Access Toolbar row. Default True. |
| `ShowApplicationButton: Boolean` | `Boolean` | Shows the application button at the left of the tab row. Default True. |
| `ApplicationButtonCaption: string` | `string` | Caption of the application button. Default 'File'. |
| `ApplicationMenu: TPopupMenu` | `TPopupMenu` | Shown below the application button when the ribbon has no backstage commands and no backstage pages. |
| `Backstage: TsgcFMXRibbonBackstage` | [TsgcFMXRibbonBackstage](./TsgcFMXRibbonBackstage.md) | The backstage shown by the application button. See TsgcFMXRibbonBackstage. |
| `BackstageCommands: TsgcRibbonBackstageCommands` | [TsgcRibbonBackstageCommands](./TsgcRibbonBackstageCommands.md) | The commands of the left strip of the backstage. See Backstage. |
| `Images: TCustomImageList` | `TCustomImageList` | Small images (16 x 16) of ImageIndex. A multi-resolution image list gives sharp icons at every scale. |
| `LargeImages: TCustomImageList` | `TCustomImageList` | Large images (32 x 32) of LargeImageIndex and of the gallery cells. Without it the large icons are scaled up from Images. See Images. |
| `Theme: TsgcUITheme` | [TsgcUITheme](./TsgcUITheme.md) | utDefault (default, follows the application theme), utLight, utDark, utHighContrast or utCustom. See Themes. |
| `AccentColor: TsgcUIColor` | `TsgcUIColor` | Colour of the application button, the selected tab underline and the focus ring, as $AARRGGBB. 0 (default) uses the accent of the theme. |
| `WheelChangesTab: Boolean` | `Boolean` | The mouse wheel over the tab row selects the previous or the next tab. Default True. |
| `Align` |  |  |
| `Anchors: TAnchors` | `TAnchors` |  |
| `CanFocus` |  |  |
| `Enabled: Boolean` | `Boolean` |  |
| `HitTest` |  |  |
| `Margins` |  |  |
| `MaxFPS: Integer` | `Integer` |  |
| `Opacity` |  |  |
| `Position` |  |  |
| `Size` |  |  |
| `TabOrder: TTabOrder` | `TTabOrder` |  |
| `TabStop: Boolean` | `Boolean` |  |
| `ParentShowHint: Boolean` | `Boolean` |  |
| `ShowHint: Boolean` | `Boolean` |  |
| `Visible: Boolean` | `Boolean` |  |
| `Width` |  |  |
| `FrameCount: Cardinal (read-only)` | `Cardinal` |  |
| `OverlayFrameCount: Cardinal (read-only)` | `Cardinal` |  |
| `BiDiMode: TBiDiMode` | `TBiDiMode` |  |
| `ParentBiDiMode: Boolean` | `Boolean` |  |
| `AccessibleName: string` | `string` |  |
| `AccessibleDescription: string` | `string` |  |

## Events

| Delphi | Type | Description |
| --- | --- | --- |
| `OnItemClick: TsgcRibbonItemEvent` | [TsgcRibbonItemEvent](./TsgcRibbonItemEvent.md) | An item is activated by the mouse, the keyboard, a KeyTip or the QAT. It fires after the OnClick of the item (or its Action). A toggle or check box has already changed Down. |
| `OnGalleryItemClick: TsgcRibbonGalleryItemEvent` | [TsgcRibbonGalleryItemEvent](./TsgcRibbonGalleryItemEvent.md) | A gallery cell is chosen, inline or in the dropdown. aIndex is the gallery item index. |
| `OnDialogLauncherClick: TsgcRibbonGroupEvent` | [TsgcRibbonGroupEvent](./TsgcRibbonGroupEvent.md) | The dialog launcher of a group (ShowDialogLauncher) is clicked. |
| `OnTabChange: TNotifyEvent` | `TNotifyEvent` | ActiveTab changes. |
| `OnMinimizedChange: TNotifyEvent` | `TNotifyEvent` | Minimized changes. |
| `OnQATChange: TNotifyEvent` | `TNotifyEvent` | The user adds or removes a QAT item or moves the QAT. |
| `OnItemTextChange: TsgcRibbonItemEvent` | [TsgcRibbonItemEvent](./TsgcRibbonItemEvent.md) | The in-place editor of an edit or editable combo box commits its Text (Enter or focus loss; Esc cancels). |
| `OnApplicationButtonClick: TNotifyEvent` | `TNotifyEvent` | The application button is clicked. |
| `OnBackstageCommand: TsgcRibbonBackstageCommandEvent` | [TsgcRibbonBackstageCommandEvent](./TsgcRibbonBackstageCommandEvent.md) | An rbkCommand of the backstage is chosen. The backstage closes. |
| `OnEnter: TNotifyEvent` | `TNotifyEvent` |  |
| `OnExit: TNotifyEvent` | `TNotifyEvent` |  |
| `OnResize: TNotifyEvent` | `TNotifyEvent` |  |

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

