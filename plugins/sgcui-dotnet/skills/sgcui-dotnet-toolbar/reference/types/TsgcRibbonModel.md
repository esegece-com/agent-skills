# TsgcRibbonModel

namespace: esegece.sgcToolbar
assembly: esegece.sgcToolbar

## Properties

| Property | Type |
| --- | --- |
| `uint AccentColor { get; set; }` | `uint` |
| `int ActiveTab { get; set; }` | `int` |
| `string AppButtonEffectiveKeyTip { get; }` | `string` |
| `TsgcUIRect AppButtonRect { get; }` | [TsgcUIRect](TsgcUIRect.md) |
| `string ApplicationButtonCaption { get; set; }` | `string` |
| `TsgcRibbonBackstageCommands BackstageCommands { get; set; }` | [TsgcRibbonBackstageCommands](TsgcRibbonBackstageCommands.md) |
| `TsgcUIRect BodyRect { get; }` | [TsgcUIRect](TsgcUIRect.md) |
| `TsgcRibbonCommandSource CommandSource { get; }` | [TsgcRibbonCommandSource](TsgcRibbonCommandSource.md) |
| `TsgcRibbonHit FocusedHit { get; set; }` | [TsgcRibbonHit](TsgcRibbonHit.md) |
| `bool HasScroll { get; }` | `bool` |
| `TsgcRibbonHit HotHit { get; set; }` | [TsgcRibbonHit](TsgcRibbonHit.md) |
| `TsgcRibbonKeyTipScope KeyTipScope { get; }` | [TsgcRibbonKeyTipScope](TsgcRibbonKeyTipScope.md) |
| `bool KeyTipsVisible { get; }` | `bool` |
| `double LayoutScale { get; }` | `double` |
| `int LayoutTab { get; }` | `int` |
| `int LayoutWidth { get; }` | `int` |
| `int MaxScroll { get; }` | `int` |
| `TsgcUIRect MinimizeRect { get; }` | [TsgcUIRect](TsgcUIRect.md) |
| `bool Minimized { get; set; }` | `bool` |
| `TsgcUINotifyEvent OnApplicationButtonClick { get; set; }` | [TsgcUINotifyEvent](TsgcUINotifyEvent.md) |
| `TsgcRibbonBackstageCommandEvent OnBackstageCommand { get; set; }` | [TsgcRibbonBackstageCommandEvent](TsgcRibbonBackstageCommandEvent.md) |
| `TsgcUINotifyEvent OnChange { get; set; }` | [TsgcUINotifyEvent](TsgcUINotifyEvent.md) |
| `TsgcRibbonGroupEvent OnDialogLauncherClick { get; set; }` | [TsgcRibbonGroupEvent](TsgcRibbonGroupEvent.md) |
| `TsgcRibbonGalleryItemEvent OnGalleryItemClick { get; set; }` | [TsgcRibbonGalleryItemEvent](TsgcRibbonGalleryItemEvent.md) |
| `TsgcRibbonImageEvent OnGetImage { get; set; }` | [TsgcRibbonImageEvent](TsgcRibbonImageEvent.md) |
| `TsgcRibbonItemEvent OnItemClick { get; set; }` | [TsgcRibbonItemEvent](TsgcRibbonItemEvent.md) |
| `TsgcRibbonItemEvent OnItemTextChange { get; set; }` | [TsgcRibbonItemEvent](TsgcRibbonItemEvent.md) |
| `TsgcUINotifyEvent OnMinimizedChange { get; set; }` | [TsgcUINotifyEvent](TsgcUINotifyEvent.md) |
| `TsgcUINotifyEvent OnQATChange { get; set; }` | [TsgcUINotifyEvent](TsgcUINotifyEvent.md) |
| `TsgcUINotifyEvent OnTabChange { get; set; }` | [TsgcUINotifyEvent](TsgcUINotifyEvent.md) |
| `object Owner { get; set; }` | `object` |
| `TsgcRibbonHit PressedHit { get; set; }` | [TsgcRibbonHit](TsgcRibbonHit.md) |
| `TsgcUIRect QATCustomizeRect { get; }` | [TsgcUIRect](TsgcUIRect.md) |
| `TsgcRibbonQATPosition QATPosition { get; set; }` | [TsgcRibbonQATPosition](TsgcRibbonQATPosition.md) |
| `TsgcUIRect QATRect { get; }` | [TsgcUIRect](TsgcUIRect.md) |
| `TsgcRibbonQATItems QuickAccess { get; set; }` | [TsgcRibbonQATItems](TsgcRibbonQATItems.md) |
| `TsgcUIRect ScrollLeftRect { get; }` | [TsgcUIRect](TsgcUIRect.md) |
| `int ScrollPosition { get; set; }` | `int` |
| `TsgcUIRect ScrollRightRect { get; }` | [TsgcUIRect](TsgcUIRect.md) |
| `bool ShowApplicationButton { get; set; }` | `bool` |
| `bool ShowQAT { get; set; }` | `bool` |
| `TsgcUIRect TabRowRect { get; }` | [TsgcUIRect](TsgcUIRect.md) |
| `TsgcRibbonTabs Tabs { get; set; }` | [TsgcRibbonTabs](TsgcRibbonTabs.md) |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](TsgcUITheme.md) |

## Methods

| Method | Returns |
| --- | --- |
| `TsgcRibbonTab ActiveTabItem()` | [TsgcRibbonTab](TsgcRibbonTab.md) |
| `void Assign(object Source)` | `void` |
| `void AssignKeyTips()` | `void` |
| `void BeginUpdate()` | `void` |
| `void EndUpdate()` | `void` |
| `TsgcRibbonItem FindItem(string aName)` | [TsgcRibbonItem](TsgcRibbonItem.md) |
| `int FlatIndexOf(TsgcRibbonItem aItem)` | `int` |
| `TsgcRibbonItem FlatItem(int aIndex)` | [TsgcRibbonItem](TsgcRibbonItem.md) |
| `int FlatItemCount()` | `int` |
| `uint GetAccent()` | `uint` |
| `TsgcRibbonHit HitTest(double aX, double aY)` | [TsgcRibbonHit](TsgcRibbonHit.md) |
| `void Layout(int aWidth, double aScale, TsgcUICanvas aCanvas)` | `void` |
| `void Layout(int aWidth, double aScale, TsgcToolbarMeasureEvent aMeasure)` | `void` |
| `void LoadLayout(string aJSON)` | `void` |
| `void LoadLayoutFromFile(string aFileName)` | `void` |
| `void LoadLayoutFromStream(Stream aStream)` | `void` |
| `int PreferredHeight(double aScale)` | `int` |
| `void Render(TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale)` | `void` |
| `string SaveLayout()` | `string` |
| `void SaveLayoutToFile(string aFileName)` | `void` |
| `void SaveLayoutToStream(Stream aStream)` | `void` |
| `void SaveToSVG(Stream aStream, int aWidth, int aHeight, double aScale)` | `void` |
| `void SaveToSVG(string aFileName, int aWidth, int aHeight, double aScale)` | `void` |
| `void SetKeyTipState(bool aVisible, TsgcRibbonKeyTipScope aScope)` | `void` |

