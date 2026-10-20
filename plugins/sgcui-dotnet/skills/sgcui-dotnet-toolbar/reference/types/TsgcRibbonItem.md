# TsgcRibbonItem

namespace: esegece.sgcToolbar
assembly: esegece.sgcToolbar

## Properties

| Property | Type |
| --- | --- |
| `string Badge { get; set; }` | `string` |
| `uint BadgeColor { get; set; }` | `uint` |
| `TsgcUIRect BoundsRect { get; }` | [TsgcUIRect](TsgcUIRect.md) |
| `string Caption { get; set; }` | `string` |
| `TsgcRibbonCollectionBase Collection { get; }` | [TsgcRibbonCollectionBase](TsgcRibbonCollectionBase.md) |
| `ICommand Command { get; set; }` | `ICommand` |
| `object CommandParameter { get; set; }` | `object` |
| `bool Down { get; set; }` | `bool` |
| `object DropdownMenu { get; set; }` | `object` |
| `TsgcUIRect DropdownRect { get; }` | [TsgcUIRect](TsgcUIRect.md) |
| `string EffectiveKeyTip { get; }` | `string` |
| `bool Enabled { get; set; }` | `bool` |
| `TsgcRibbonGallery Gallery { get; set; }` | [TsgcRibbonGallery](TsgcRibbonGallery.md) |
| `int GalleryColumns { get; }` | `int` |
| `string Glyph { get; set; }` | `string` |
| `TsgcRibbonGroup Group { get; }` | [TsgcRibbonGroup](TsgcRibbonGroup.md) |
| `int GroupIndex { get; set; }` | `int` |
| `string Hint { get; set; }` | `string` |
| `int ImageIndex { get; set; }` | `int` |
| `TsgcRibbonGroupLevel InGroupLevel { get; }` | [TsgcRibbonGroupLevel](TsgcRibbonGroupLevel.md) |
| `int Index { get; }` | `int` |
| `int ItemIndex { get; set; }` | `int` |
| `TsgcRibbonStrings Items { get; set; }` | [TsgcRibbonStrings](TsgcRibbonStrings.md) |
| `string KeyTip { get; set; }` | `string` |
| `TsgcRibbonItemKind Kind { get; set; }` | [TsgcRibbonItemKind](TsgcRibbonItemKind.md) |
| `int LargeImageIndex { get; set; }` | `int` |
| `bool LayoutShowCaption { get; }` | `bool` |
| `TsgcRibbonItemSize LayoutSize { get; }` | [TsgcRibbonItemSize](TsgcRibbonItemSize.md) |
| `bool MirrorGlyph { get; set; }` | `bool` |
| `string Name { get; set; }` | `string` |
| `TsgcUINotifyEvent OnClick { get; set; }` | [TsgcUINotifyEvent](TsgcUINotifyEvent.md) |
| `bool ReadOnly { get; set; }` | `bool` |
| `bool ShowCaption { get; set; }` | `bool` |
| `bool Shown { get; }` | `bool` |
| `TsgcRibbonItemSize Size { get; set; }` | [TsgcRibbonItemSize](TsgcRibbonItemSize.md) |
| `int Tag { get; set; }` | `int` |
| `string Text { get; set; }` | `string` |
| `bool Visible { get; set; }` | `bool` |
| `int Width { get; set; }` | `int` |

## Methods

| Method | Returns |
| --- | --- |
| `void Assign(object Source)` | `void` |
| `void Click()` | `void` |
| `bool HasIcon()` | `bool` |
| `void InitiateAction()` | `void` |
| `TsgcRibbonModel Model()` | [TsgcRibbonModel](TsgcRibbonModel.md) |
| `string ToString()` | `string` |

