# TsgcRibbonItem

kind: class
unit: sgcToolbar_Ribbon_Model

## Overview

**Unit:** sgcToolbar_Ribbon_Model

**TsgcRibbonItem** is a command of a group, an item of its **Items** collection (TsgcRibbonItems). Its **Kind** selects what it is:

| Kind | Description |
| --- | --- |
| rikButton | A push button (default). |
| rikSplitButton | A button with a separate dropdown part that opens DropdownMenu. |
| rikDropdown | A button that opens DropdownMenu. |
| rikToggle | A button that stays down; with GroupIndex > 0 it is a radio item of its group. |
| rikCheckBox | A check box with a caption; Down is the checked state. |
| rikComboBox | A combo box of Items with ItemIndex; editable unless ReadOnly. |
| rikEdit | A text field with Text, edited in place. |
| rikGallery | A gallery of image cells, see TsgcRibbonGallery. |
| rikSeparator | A vertical line between columns. |
| rikLabel | A text label. |

The Ribbon is not part of the Community edition (SGC_TOOLBAR_ADVANCED): its units compile empty and the ribbon components are not registered. In .NET the Community packages have no ribbon classes. See Editions.

### Read-only

| Member | Description |
| --- | --- |
| Group | The group that owns the item. |
| BoundsRect, DropdownRect | Rectangles of the last layout, device pixels. |
| Shown | False when the item is hidden or inside a collapsed group. |
| InGroupLevel | The level of its group in the last layout. |
| LayoutSize, LayoutShowCaption | The size and caption state actually drawn after the adaptive layout. |
| GalleryColumns | Columns of an inline gallery in the last layout, 0 when it is a dropdown button. |
| EffectiveKeyTip | The KeyTip in use, explicit or automatic. |

### Example

```pascal
oItem := oGroup.Items.Add;
oItem.Name := 'Bold';
oItem.Caption := 'Bold';
oItem.Kind := rikToggle;
oItem.Size := risSmall;
oItem.ShowCaption := False;
oItem.KeyTip := '1';
oItem.ImageIndex := 5;

oItem := oGroup.Items.Add;
oItem.Name := 'FontSize';
oItem.Kind := rikComboBox;
oItem.Width := 48;
oItem.Items.CommaText := '8,9,10,11,12,14,16';
oItem.Text := '11';
```

## Properties

| Delphi | Type | Description |
| --- | --- | --- |
| `Group: TsgcRibbonGroup (read-only)` | [TsgcRibbonGroup](./TsgcRibbonGroup.md) | The group that owns the item. |
| `BoundsRect: TsgcUIRect (read-only)` | [TsgcUIRect](./TsgcUIRect.md) | Rectangles of the last layout, device pixels. |
| `DropdownRect: TsgcUIRect (read-only)` | [TsgcUIRect](./TsgcUIRect.md) | Rectangles of the last layout, device pixels. |
| `Shown: Boolean (read-only)` | `Boolean` | False when the item is hidden or inside a collapsed group. |
| `InGroupLevel: TsgcRibbonGroupLevel (read-only)` | [TsgcRibbonGroupLevel](./TsgcRibbonGroupLevel.md) | The level of its group in the last layout. |
| `LayoutSize: TsgcRibbonItemSize (read-only)` | [TsgcRibbonItemSize](./TsgcRibbonItemSize.md) | The size and caption state actually drawn after the adaptive layout. |
| `LayoutShowCaption: Boolean (read-only)` | `Boolean` | The size and caption state actually drawn after the adaptive layout. |
| `GalleryColumns: Integer (read-only)` | `Integer` | Columns of an inline gallery in the last layout, 0 when it is a dropdown button. |
| `EffectiveKeyTip: string (read-only)` | `string` | The KeyTip in use, explicit or automatic. |
| `Name: string` | `string` | Identifier of the item, case insensitive. Only items with a Name can be in the QAT, and SaveLayout stores the QAT by Name. |
| `Kind: TsgcRibbonItemKind` | [TsgcRibbonItemKind](./TsgcRibbonItemKind.md) | See above. Default rikButton. |
| `Caption: string` | `string` | Text of the item. A large item splits it in two lines. |
| `Hint: string` | `string` | Tooltip text. |
| `KeyTip: string` | `string` | Explicit KeyTip, one or two characters. Empty (default) assigns one automatically. Captions in non-Latin scripts need an explicit KeyTip. See KeyTips. |
| `Glyph: string` | `string` | Text drawn in the icon slot when there is no image. |
| `MirrorGlyph: Boolean` | `Boolean` | Flips the image in a right to left ribbon. Default False. |
| `ImageIndex: Integer` | `Integer` | Index into Images (small icon). Default -1. |
| `LargeImageIndex: Integer` | `Integer` | Index into LargeImages (large icon). -1 (default) scales up the ImageIndex image. |
| `Badge: string` | `string` | Short text drawn as a pill at the top right of the icon, for example a count. Empty, the default, draws no badge. See Badges. |
| `BadgeColor: TsgcUIColor` | `TsgcUIColor` | Fill colour of the badge. 0, the default, uses the accent colour of the theme. |
| `Size: TsgcRibbonItemSize` | [TsgcRibbonItemSize](./TsgcRibbonItemSize.md) | risLarge (default, 32 px icon with the caption below) or risSmall (16 px icon with the caption at the right). The adaptive layout can show a large item small. |
| `ShowCaption: Boolean` | `Boolean` | Default True. False shows only the icon. |
| `Enabled: Boolean` | `Boolean` | Default True. |
| `Visible: Boolean` | `Boolean` | Default True. |
| `Down: Boolean` | `Boolean` | State of a toggle or check box. Default False. |
| `GroupIndex: Integer` | `Integer` | Toggles of the same group with the same GroupIndex above 0 act as radio items. Default 0. |
| `Width: Integer` | `Integer` | Width of the field of an edit or combo box, logical pixels. Default 100. |
| `DropdownMenu: TComponent` | `TComponent` | A TPopupMenu (VCL or FMX) opened by a dropdown or the dropdown part of a split button. In .NET the menu type of the host. |
| `Text: string` | `string` | Text of an edit or combo box. |
| `Items: TStrings` | `TStrings` | The list of a combo box. |
| `ItemIndex: Integer` | `Integer` | Selected entry of a combo box. Default -1. |
| `ReadOnly: Boolean` | `Boolean` | A read only combo box only selects from Items; a read only edit cannot be edited. Default False. |
| `Gallery: TsgcRibbonGallery` | [TsgcRibbonGallery](./TsgcRibbonGallery.md) | The gallery of an rikGallery item. |
| `Tag: Integer` | `Integer` | Free for the application. |
| `Action: TBasicAction` | `TBasicAction` | Links the item to an action, see Action links. In .NET the item has **Command** (ICommand) and **CommandParameter** instead. |

## Events

| Delphi | Type | Description |
| --- | --- | --- |
| `OnClick: TNotifyEvent` | `TNotifyEvent` | Fired when the item is activated, before OnItemClick of the ribbon. When it is assigned, the action is not executed. |

## Methods

```pascal
procedure Assign(Source: TPersistent);
function HasIcon: Boolean;
function Model: TsgcRibbonModel;
procedure Click(aComponent: TComponent = nil);
procedure InitiateAction;
```

| Methods | Description |
| --- | --- |
| `HasIcon` | True when the item has an image or a Glyph. |
| `Model` | The model of the ribbon, nil when the item is not in one. |
| `Click` | Runs OnClick, or executes the Action with aComponent as its ActionComponent. |
| `InitiateAction` | Updates the item from its action. |

## Method details

### HasIcon

True when the item has an image or a Glyph.

```pascal
function HasIcon: Boolean;
```

```cpp
bool __fastcall HasIcon();
```

### Model

The model of the ribbon, nil when the item is not in one.

```pascal
function Model: TsgcRibbonModel;
```

```cpp
TsgcRibbonModel * __fastcall Model();
```

### Click

Runs OnClick, or executes the Action with aComponent as its ActionComponent.

```pascal
procedure Click(aComponent: TComponent = nil);
```

```cpp
void __fastcall Click(TComponent * aComponent = nil);
```

### InitiateAction

Updates the item from its action.

```pascal
procedure InitiateAction;
```

```cpp
void __fastcall InitiateAction();
```

