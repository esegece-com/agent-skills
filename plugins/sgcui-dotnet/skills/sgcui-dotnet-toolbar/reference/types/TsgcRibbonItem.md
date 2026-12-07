# TsgcRibbonItem

namespace: esegece.sgcToolbar
assembly: esegece.sgcToolbar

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

```csharp
TsgcRibbonItem oItem = oGroup.Items.Add();
oItem.Name = "Bold";
oItem.Caption = "Bold";
oItem.Kind = TsgcRibbonItemKind.rikToggle;
oItem.Size = TsgcRibbonItemSize.risSmall;
oItem.ShowCaption = false;
oItem.ImageIndex = 5;

oItem = oGroup.Items.Add();
oItem.Name = "FontSize";
oItem.Kind = TsgcRibbonItemKind.rikComboBox;
oItem.Width = 48;
foreach (string s in new[] { "8", "9", "10", "11", "12" })
  oItem.Items.Add(s);
oItem.Text = "11";
```

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `string Badge { get; set; }` | `string` | Short text drawn as a pill at the top right of the icon, for example a count. Empty, the default, draws no badge. See Badges. |
| `uint BadgeColor { get; set; }` | `uint` | Fill colour of the badge. 0, the default, uses the accent colour of the theme. |
| `TsgcUIRect BoundsRect { get; }` | [TsgcUIRect](TsgcUIRect.md) | Rectangles of the last layout, device pixels. |
| `string Caption { get; set; }` | `string` | Text of the item. A large item splits it in two lines. |
| `TsgcRibbonCollectionBase Collection { get; }` | [TsgcRibbonCollectionBase](TsgcRibbonCollectionBase.md) | |
| `ICommand Command { get; set; }` | `ICommand` | |
| `object CommandParameter { get; set; }` | `object` | |
| `bool Down { get; set; }` | `bool` | State of a toggle or check box. Default False. |
| `object DropdownMenu { get; set; }` | `object` | A TPopupMenu (VCL or FMX) opened by a dropdown or the dropdown part of a split button. In .NET the menu type of the host. |
| `TsgcUIRect DropdownRect { get; }` | [TsgcUIRect](TsgcUIRect.md) | Rectangles of the last layout, device pixels. |
| `string EffectiveKeyTip { get; }` | `string` | The KeyTip in use, explicit or automatic. |
| `bool Enabled { get; set; }` | `bool` | Default True. |
| `TsgcRibbonGallery Gallery { get; set; }` | [TsgcRibbonGallery](TsgcRibbonGallery.md) | The gallery of an rikGallery item. |
| `int GalleryColumns { get; }` | `int` | Columns of an inline gallery in the last layout, 0 when it is a dropdown button. |
| `string Glyph { get; set; }` | `string` | Text drawn in the icon slot when there is no image. |
| `TsgcRibbonGroup Group { get; }` | [TsgcRibbonGroup](TsgcRibbonGroup.md) | The group that owns the item. |
| `int GroupIndex { get; set; }` | `int` | Toggles of the same group with the same GroupIndex above 0 act as radio items. Default 0. |
| `string Hint { get; set; }` | `string` | Tooltip text. |
| `int ImageIndex { get; set; }` | `int` | Index into Images (small icon). Default -1. |
| `TsgcRibbonGroupLevel InGroupLevel { get; }` | [TsgcRibbonGroupLevel](TsgcRibbonGroupLevel.md) | The level of its group in the last layout. |
| `int Index { get; }` | `int` | |
| `int ItemIndex { get; set; }` | `int` | Selected entry of a combo box. Default -1. |
| `TsgcRibbonStrings Items { get; set; }` | [TsgcRibbonStrings](TsgcRibbonStrings.md) | The list of a combo box. |
| `string KeyTip { get; set; }` | `string` | Explicit KeyTip, one or two characters. Empty (default) assigns one automatically. Captions in non-Latin scripts need an explicit KeyTip. See KeyTips. |
| `TsgcRibbonItemKind Kind { get; set; }` | [TsgcRibbonItemKind](TsgcRibbonItemKind.md) | See above. Default rikButton. |
| `int LargeImageIndex { get; set; }` | `int` | Index into LargeImages (large icon). -1 (default) scales up the ImageIndex image. |
| `bool LayoutShowCaption { get; }` | `bool` | The size and caption state actually drawn after the adaptive layout. |
| `TsgcRibbonItemSize LayoutSize { get; }` | [TsgcRibbonItemSize](TsgcRibbonItemSize.md) | The size and caption state actually drawn after the adaptive layout. |
| `bool MirrorGlyph { get; set; }` | `bool` | Flips the image in a right to left ribbon. Default False. |
| `string Name { get; set; }` | `string` | Identifier of the item, case insensitive. Only items with a Name can be in the QAT, and SaveLayout stores the QAT by Name. |
| `TsgcUINotifyEvent OnClick { get; set; }` | [TsgcUINotifyEvent](TsgcUINotifyEvent.md) | Fired when the item is activated, before OnItemClick of the ribbon. When it is assigned, the action is not executed. |
| `bool ReadOnly { get; set; }` | `bool` | A read only combo box only selects from Items; a read only edit cannot be edited. Default False. |
| `bool ShowCaption { get; set; }` | `bool` | Default True. False shows only the icon. |
| `bool Shown { get; }` | `bool` | False when the item is hidden or inside a collapsed group. |
| `TsgcRibbonItemSize Size { get; set; }` | [TsgcRibbonItemSize](TsgcRibbonItemSize.md) | risLarge (default, 32 px icon with the caption below) or risSmall (16 px icon with the caption at the right). The adaptive layout can show a large item small. |
| `int Tag { get; set; }` | `int` | Free for the application. |
| `string Text { get; set; }` | `string` | Text of an edit or combo box. |
| `bool Visible { get; set; }` | `bool` | Default True. |
| `int Width { get; set; }` | `int` | Width of the field of an edit or combo box, logical pixels. Default 100. |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `void Assign(object Source)` | `void` | |
| `void Click()` | `void` | Runs OnClick, or executes the Action with aComponent as its ActionComponent. |
| `bool HasIcon()` | `bool` | True when the item has an image or a Glyph. |
| `void InitiateAction()` | `void` | Updates the item from its action. |
| `TsgcRibbonModel Model()` | [TsgcRibbonModel](TsgcRibbonModel.md) | The model of the ribbon, nil when the item is not in one. |
| `string ToString()` | `string` | |

