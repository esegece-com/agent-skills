# TsgcVCLRibbon

kind: class
unit: sgcToolbar_Ribbon_VCL

## Overview

**Unit:** sgcToolbar_Ribbon_VCL

**TsgcVCLRibbon** is the VCL ribbon, Windows only: an Office style command bar with tabs, groups that adapt to the width, galleries, a Quick Access Toolbar, KeyTips, a minimized mode and a backstage. It is aligned to the top by default and paints its model through the sgcUICore VCL control base. See Ribbon overview.

The Ribbon is not part of the Community edition (SGC_TOOLBAR_ADVANCED): its units compile empty and the ribbon components are not registered. In .NET the Community packages have no ribbon classes. See Editions.

### Height

The height is forced from **Model.PreferredHeight**: 158 logical pixels with the QAT row, 132 without it and 52 when minimized (QAT and tab rows), multiplied by the scale of the monitor. Any other height is ignored.

### Keyboard and KeyTips

The ribbon chains the WindowProc of its parent form, with no global hook and no Application.OnMessage: a tap of Alt or F10 shows the KeyTips, and Alt plus a letter runs the KeyTip directly. A TMainMenu of the form takes precedence, it keeps the Alt tap and the letters it claims. The mouse never takes the focus. See KeyTips.

### Example

```pascal
uses
  Classes, SysUtils, Controls, Forms, ImgList, Menus,
  sgcUICore_Theme, sgcToolbar_Ribbon_Model, sgcToolbar_Ribbon_VCL;

procedure TMainForm.FormCreate(Sender: TObject);
var
  oTab: TsgcRibbonTab;
  oGroup: TsgcRibbonGroup;
  oItem: TsgcRibbonItem;
begin
  Ribbon := TsgcVCLRibbon.Create(Self);
  Ribbon.Parent := Self;             // Align is alTop
  Ribbon.Images := Images16;         // 16 x 16
  Ribbon.LargeImages := Images32;    // 32 x 32
  Ribbon.Model.BeginUpdate;
  try
    oTab := Ribbon.Tabs.Add;
    oTab.Caption := 'Home';
    oGroup := oTab.Groups.Add;
    oGroup.Caption := 'Clipboard';
    oGroup.ImageIndex := 0;          // icon of the collapsed group
    oItem := oGroup.Items.Add;
    oItem.Name := 'Paste';           // the Name is used by the QAT and SaveLayout
    oItem.Caption := 'Paste';
    oItem.Kind := rikSplitButton;
    oItem.ImageIndex := 0;
    oItem.LargeImageIndex := 0;
    oItem.DropdownMenu := PasteMenu;
    oItem := oGroup.Items.Add;
    oItem.Name := 'Cut';
    oItem.Caption := 'Cut';
    oItem.Size := risSmall;
    oItem.ImageIndex := 1;
    oItem.OnClick := CutClick;
    Ribbon.QuickAccess.Add.ItemName := 'Paste';
  finally
    Ribbon.Model.EndUpdate;
  end;
  Ribbon.OnItemClick := RibbonItemClick;
end;

procedure TMainForm.RibbonItemClick(Sender: TObject; aItem: TsgcRibbonItem);
begin
  Caption := aItem.Name;
end;
```

## Properties

| Delphi | Type | Description |
| --- | --- | --- |
| `QATMenu: TPopupMenu (read-only)` | `TPopupMenu` | The QAT customize menu, nil before the first one. |
| `Model: TsgcRibbonModel (read-only)` | [TsgcRibbonModel](./TsgcRibbonModel.md) | The model of the ribbon. See TsgcRibbonModel. |
| `Controller: TsgcRibbonController (read-only)` | [TsgcRibbonController](./TsgcRibbonController.md) | The neutral input state machine (KeyTip mode, hot, pressed and focused element). |
| `Popup: TsgcVCLRibbonPopup (read-only)` | [TsgcVCLRibbonPopup](./TsgcVCLRibbonPopup.md) | The popup window of collapsed groups, the minimized tab and the gallery dropdown, nil before the first popup. |
| `Editor: TsgcVCLRibbonEdit (read-only)` | [TsgcVCLRibbonEdit](./TsgcVCLRibbonEdit.md) | The in-place editor of edit and combo box items, and whether it is open. |
| `Editing: Boolean (read-only)` | `Boolean` | The in-place editor of edit and combo box items, and whether it is open. |
| `FormHook: TsgcVCLRibbonFormHook (read-only)` | [TsgcVCLRibbonFormHook](./TsgcVCLRibbonFormHook.md) | The hook of the parent form that receives the KeyTip keys, nil when none. |
| `QATHost: TControl` | `TControl` | The control that shows the QAT outside the ribbon, set by TsgcVCLRibbonForm to its title bar QAT. While it is assigned and the QAT is above, the ribbon lays the QAT out in the rectangle of the host (Model.QATExternalRect), does not reserve the QAT row and repaints the host with itself. Used by the ribbon form, you do not set it yourself. |
| `Tabs: TsgcRibbonTabs` | [TsgcRibbonTabs](./TsgcRibbonTabs.md) | The tabs, in display order. See TsgcRibbonTab. |
| `ActiveTab: Integer` | `Integer` | Index of the selected tab. Default 0. A hidden tab is skipped and the first visible tab is shown. |
| `Minimized: Boolean` | `Boolean` | Shows only the QAT and the tab row. Default False. See Minimize. |
| `QuickAccess: TsgcRibbonQATItems` | [TsgcRibbonQATItems](./TsgcRibbonQATItems.md) | The items of the Quick Access Toolbar, by item Name. See Quick Access Toolbar. |
| `QATPosition: TsgcRibbonQATPosition` | [TsgcRibbonQATPosition](./TsgcRibbonQATPosition.md) | rqpAbove (default) or rqpBelow the ribbon. |
| `ShowQAT: Boolean` | `Boolean` | Shows the Quick Access Toolbar row. Default True. |
| `ShowApplicationButton: Boolean` | `Boolean` | Shows the application button at the left of the tab row. Default True. |
| `ApplicationButtonCaption: string` | `string` | Caption of the application button. Default 'File'. |
| `ApplicationMenu: TPopupMenu` | `TPopupMenu` | Shown below the application button when the ribbon has no backstage commands and no backstage pages. |
| `Backstage: TsgcVCLRibbonBackstage` | [TsgcVCLRibbonBackstage](./TsgcVCLRibbonBackstage.md) | The backstage shown by the application button. See TsgcVCLRibbonBackstage. |
| `BackstageCommands: TsgcRibbonBackstageCommands` | [TsgcRibbonBackstageCommands](./TsgcRibbonBackstageCommands.md) | The commands of the left strip of the backstage. See Backstage. |
| `Images: TCustomImageList` | `TCustomImageList` | Small images (16 x 16) of ImageIndex. Every image is converted once to ARGB and cached per size until the list changes. |
| `LargeImages: TCustomImageList` | `TCustomImageList` | Large images (32 x 32) of LargeImageIndex and of the gallery cells. Without it the large icons are scaled up from Images. See Images. |
| `Theme: TsgcUITheme` | [TsgcUITheme](./TsgcUITheme.md) | utDefault (default, follows the application theme), utLight, utDark, utHighContrast or utCustom. See Themes. |
| `AccentColor: TsgcUIColor` | `TsgcUIColor` | Colour of the application button, the selected tab underline and the focus ring, as $AARRGGBB. 0 (default) uses the accent of the theme. |
| `WheelChangesTab: Boolean` | `Boolean` | The mouse wheel over the tab row selects the previous or the next tab. Default True. |
| `Align` |  |  |
| `Anchors: TAnchors` | `TAnchors` |  |
| `Constraints: TSizeConstraints` | `TSizeConstraints` |  |
| `Enabled: Boolean` | `Boolean` |  |
| `MaxFPS: Integer` | `Integer` |  |
| `ParentShowHint: Boolean` | `Boolean` |  |
| `PopupMenu` |  |  |
| `ShowHint: Boolean` | `Boolean` |  |
| `TabOrder: TTabOrder` | `TTabOrder` |  |
| `TabStop: Boolean` | `Boolean` |  |
| `Visible: Boolean` | `Boolean` |  |
| `FrameCount: Cardinal (read-only)` | `Cardinal` |  |
| `OverlayFrameCount: Cardinal (read-only)` | `Cardinal` |  |
| `BiDiMode: TBiDiMode` | `TBiDiMode` |  |
| `ParentBiDiMode: Boolean` | `Boolean` |  |
| `AccessibleName: string` | `string` |  |
| `AccessibleDescription: string` | `string` |  |

## Events

| Delphi | Type | Description |
| --- | --- | --- |
| `OnContextPopup: TContextPopupEvent` | `TContextPopupEvent` |  |
| `OnEnter: TNotifyEvent` | `TNotifyEvent` |  |
| `OnExit: TNotifyEvent` | `TNotifyEvent` |  |
| `OnMouseDown: TMouseEvent` | `TMouseEvent` |  |
| `OnMouseMove: TMouseMoveEvent` | `TMouseMoveEvent` |  |
| `OnMouseUp: TMouseEvent` | `TMouseEvent` |  |
| `OnResize: TNotifyEvent` | `TNotifyEvent` |  |
| `OnItemClick: TsgcRibbonItemEvent` | [TsgcRibbonItemEvent](./TsgcRibbonItemEvent.md) | An item is activated by the mouse, the keyboard, a KeyTip or the QAT. It fires after the OnClick of the item (or its Action). A toggle or check box has already changed Down. |
| `OnGalleryItemClick: TsgcRibbonGalleryItemEvent` | [TsgcRibbonGalleryItemEvent](./TsgcRibbonGalleryItemEvent.md) | A gallery cell is chosen, inline or in the dropdown. aIndex is the gallery item index. |
| `OnDialogLauncherClick: TsgcRibbonGroupEvent` | [TsgcRibbonGroupEvent](./TsgcRibbonGroupEvent.md) | The dialog launcher of a group (ShowDialogLauncher) is clicked. |
| `OnTabChange: TNotifyEvent` | `TNotifyEvent` | ActiveTab changes. |
| `OnMinimizedChange: TNotifyEvent` | `TNotifyEvent` | Minimized changes. |
| `OnQATChange: TNotifyEvent` | `TNotifyEvent` | The user adds or removes a QAT item or moves the QAT. |
| `OnItemTextChange: TsgcRibbonItemEvent` | [TsgcRibbonItemEvent](./TsgcRibbonItemEvent.md) | The in-place editor of an edit or editable combo box commits its Text (Enter or focus loss; Esc cancels). |
| `OnApplicationButtonClick: TNotifyEvent` | `TNotifyEvent` | The application button is clicked. |
| `OnBackstageCommand: TsgcRibbonBackstageCommandEvent` | [TsgcRibbonBackstageCommandEvent](./TsgcRibbonBackstageCommandEvent.md) | An rbkCommand of the backstage is chosen. The backstage closes. |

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

| Methods | Description |
| --- | --- |
| `InitiateAction` | Updates the linked actions; called on idle. |
| `HitAtPos` | The element at a client point: application button, tab, item, dropdown part, gallery cell or arrow, launcher, collapsed group, QAT item, customize button, minimize button, scroll button or KeyTip. |
| `ClosePopups` | Closes the popup and the in-place editor. |
| `EndEdit` | Ends the in-place editor; aCommit sets the item Text and fires OnItemTextChange. |
| `ShowBackstage` | Runs the application button action: the backstage when it has commands or pages, otherwise ApplicationMenu. |
| `HideBackstage` | Runs the application button action: the backstage when it has commands or pages, otherwise ApplicationMenu. |
| `BuildQATMenu` | Fills the QAT customize menu. aItem nil lists the items that have a Name, checked when they are in the QAT; otherwise Add to or Remove from Quick Access Toolbar for aItem. Then Show below (above) the Ribbon and Minimize the Ribbon. |
| `SaveLayout` | The user layout as JSON: minimized, QAT position, active tab and QAT items. Also SaveLayoutToFile, LoadLayoutFromFile, SaveLayoutToStream and LoadLayoutFromStream. See Layout persistence. |
| `LoadLayout` | The user layout as JSON: minimized, QAT position, active tab and QAT items. Also SaveLayoutToFile, LoadLayoutFromFile, SaveLayoutToStream and LoadLayoutFromStream. See Layout persistence. |

## Method details

### InitiateAction

Updates the linked actions; called on idle.

```pascal
procedure InitiateAction;
```

```cpp
void __fastcall InitiateAction();
```

### HitAtPos

The element at a client point: application button, tab, item, dropdown part, gallery cell or arrow, launcher, collapsed group, QAT item, customize button, minimize button, scroll button or KeyTip.

```pascal
function HitAtPos(X, Y: Integer): TsgcRibbonHit;
```

```cpp
TsgcRibbonHit __fastcall HitAtPos(int X, int Y);
```

### ClosePopups

Closes the popup and the in-place editor.

```pascal
procedure ClosePopups;
```

```cpp
void __fastcall ClosePopups();
```

### EndEdit

Ends the in-place editor; aCommit sets the item Text and fires OnItemTextChange.

```pascal
procedure EndEdit(aCommit: Boolean);
```

```cpp
void __fastcall EndEdit(bool aCommit);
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

