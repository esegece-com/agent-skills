# TsgcWpfRibbon

namespace: esegece.sgcToolbar
assembly: esegece.sgcToolbar.Wpf
host: Wpf
delphi: TsgcVCLRibbon, TsgcFMXRibbon (unit sgcToolbar_Ribbon_VCL)

Add `using esegece.sgcToolbar;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## XAML

Declare the namespace on the root element of the `.xaml` file, then the control:

```xml
xmlns:sgc="https://www.esegece.com/sgcui"

<sgc:TsgcWpfRibbon x:Name="WpfRibbon1" />
```

Properties listed below can be set as XAML attributes when their type has a
text form (numbers, strings, booleans, enums); the others are set in code.

## Bindable properties

Dependency properties, the targets of bindings, styles and animations:

| Field | Property type | Owner |
| --- | --- | --- |
| `AccentColorProperty` | `uint` | `TsgcWpfRibbon` |
| `ActiveTabProperty` | `int` | `TsgcWpfRibbon` |
| `ApplicationButtonCaptionProperty` | `string` | `TsgcWpfRibbon` |
| `MinimizedProperty` | `bool` | `TsgcWpfRibbon` |
| `QATPositionProperty` | `TsgcRibbonQATPosition` | `TsgcWpfRibbon` |
| `ShowApplicationButtonProperty` | `bool` | `TsgcWpfRibbon` |
| `ShowQATProperty` | `bool` | `TsgcWpfRibbon` |
| `ThemeProperty` | `TsgcUITheme` | `TsgcWpfRibbon` |
| `WheelChangesTabProperty` | `bool` | `TsgcWpfRibbon` |

## Properties

| Property | Type |
| --- | --- |
| `uint AccentColor { get; set; }` | `uint` |
| `int ActiveTab { get; set; }` | `int` |
| `string ApplicationButtonCaption { get; set; }` | `string` |
| `ContextMenu ApplicationMenu { get; set; }` | `ContextMenu` |
| `TsgcWpfRibbonDeclarations<TsgcWpfRibbonBackstageCommand> BackstageCommands { get; }` | [TsgcWpfRibbonDeclarations<TsgcWpfRibbonBackstageCommand>](../types/TsgcWpfRibbonDeclarations`1.md) |
| `FrameworkElement BackstageHost { get; }` | `FrameworkElement` |
| `bool BackstageInAdorner { get; }` | `bool` |
| `TsgcWpfRibbonBackstageNav BackstageNav { get; }` | `TsgcWpfRibbonBackstageNav` |
| `TsgcWpfRibbonBackstagePage BackstagePage { get; }` | `TsgcWpfRibbonBackstagePage` |
| `ObservableCollection<TsgcWpfRibbonBackstagePage> BackstagePages { get; }` | `ObservableCollection<TsgcWpfRibbonBackstagePage>` |
| `int BackstageSelected { get; }` | `int` |
| `bool BackstageVisible { get; }` | `bool` |
| `TsgcRibbonController Controller { get; }` | [TsgcRibbonController](../types/TsgcRibbonController.md) |
| `TextBox EditBox { get; }` | `TextBox` |
| `TsgcRibbonItem EditItem { get; }` | [TsgcRibbonItem](../types/TsgcRibbonItem.md) |
| `uint FrameCount { get; }` | `uint` |
| `Window HookedWindow { get; }` | `Window` |
| `IList<ImageSource> Images { get; set; }` | `IList<ImageSource>` |
| `bool IsEditing { get; }` | `bool` |
| `IList<ImageSource> LargeImages { get; set; }` | `IList<ImageSource>` |
| `int MaxFPS { get; set; }` | `int` |
| `bool Minimized { get; set; }` | `bool` |
| `TsgcRibbonModel Model { get; }` | [TsgcRibbonModel](../types/TsgcRibbonModel.md) |
| `TsgcUINotifyEvent OnApplicationButtonClick { get; set; }` | [TsgcUINotifyEvent](../types/TsgcUINotifyEvent.md) |
| `TsgcRibbonBackstageCommandEvent OnBackstageCommand { get; set; }` | [TsgcRibbonBackstageCommandEvent](../types/TsgcRibbonBackstageCommandEvent.md) |
| `TsgcRibbonGroupEvent OnDialogLauncherClick { get; set; }` | [TsgcRibbonGroupEvent](../types/TsgcRibbonGroupEvent.md) |
| `TsgcRibbonGalleryItemEvent OnGalleryItemClick { get; set; }` | [TsgcRibbonGalleryItemEvent](../types/TsgcRibbonGalleryItemEvent.md) |
| `TsgcRibbonItemEvent OnItemClick { get; set; }` | [TsgcRibbonItemEvent](../types/TsgcRibbonItemEvent.md) |
| `TsgcRibbonItemEvent OnItemTextChange { get; set; }` | [TsgcRibbonItemEvent](../types/TsgcRibbonItemEvent.md) |
| `TsgcUINotifyEvent OnMinimizedChange { get; set; }` | [TsgcUINotifyEvent](../types/TsgcUINotifyEvent.md) |
| `TsgcUINotifyEvent OnQATChange { get; set; }` | [TsgcUINotifyEvent](../types/TsgcUINotifyEvent.md) |
| `TsgcUINotifyEvent OnTabChange { get; set; }` | [TsgcUINotifyEvent](../types/TsgcUINotifyEvent.md) |
| `ContextMenu OpenMenu { get; }` | `ContextMenu` |
| `uint OverlayFrameCount { get; }` | `uint` |
| `TsgcWpfRibbonPopupBody PopupBody { get; }` | `TsgcWpfRibbonPopupBody` |
| `ListBox PopupList { get; }` | `ListBox` |
| `bool PopupOpen { get; }` | `bool` |
| `ContextMenu QATMenu { get; }` | `ContextMenu` |
| `TsgcRibbonQATPosition QATPosition { get; set; }` | [TsgcRibbonQATPosition](../types/TsgcRibbonQATPosition.md) |
| `TsgcRibbonQATItems QuickAccess { get; }` | [TsgcRibbonQATItems](../types/TsgcRibbonQATItems.md) |
| `string QuickAccessNames { get; set; }` | `string` |
| `bool ShowApplicationButton { get; set; }` | `bool` |
| `bool ShowQAT { get; set; }` | `bool` |
| `TsgcWpfRibbonDeclarations<TsgcWpfRibbonTab> Tabs { get; }` | [TsgcWpfRibbonDeclarations<TsgcWpfRibbonTab>](../types/TsgcWpfRibbonDeclarations`1.md) |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](../types/TsgcUITheme.md) |
| `bool WheelChangesTab { get; set; }` | `bool` |

## Methods

| Method | Returns |
| --- | --- |
| `void ApplyDeclarations()` | `void` |
| `void BeginInit()` | `void` |
| `Point ClientToLogical(Point aPoint)` | `Point` |
| `void ClosePopups()` | `void` |
| `int CommandCount()` | `int` |
| `void ContentChanged()` | `void` |
| `void DoChooseListItem(int aIndex)` | `void` |
| `void EndEdit(bool aCommit)` | `void` |
| `void EndInit()` | `void` |
| `void ExecuteBackstageCommand(int aIndex)` | `void` |
| `bool ExecuteCommand(int aIndex)` | `bool` |
| `TsgcUIAccElement GetAccRoot()` | [TsgcUIAccElement](../types/TsgcUIAccElement.md) |
| `bool GetCommand(int aIndex, ref TsgcUICommandInfo aInfo)` | `bool` |
| `bool GetCommandImage(int aIndex, out TsgcUIARGBBuffer aImage)` | `bool` |
| `bool HandleWindowKey(Key aKey, ModifierKeys aModifiers, bool aKeyDown)` | `bool` |
| `void HideBackstage()` | `void` |
| `TsgcRibbonHit HitAtPos(double X, double Y)` | [TsgcRibbonHit](../types/TsgcRibbonHit.md) |
| `Rect ItemRect(TsgcRibbonItem aItem)` | `Rect` |
| `bool KeyTipAltChar(char aChar)` | `bool` |
| `bool KeyTipAltTap()` | `bool` |
| `void LoadLayout(string aJSON)` | `void` |
| `void LoadLayoutFromFile(string aFileName)` | `void` |
| `void LoadLayoutFromStream(Stream aStream)` | `void` |
| `Rect LogicalToClient(Rect aRect)` | `Rect` |
| `Rect ModelToClient(TsgcUIRect aRect)` | `Rect` |
| `void OverlayChanged()` | `void` |
| `bool RenderPrint(TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale)` | `bool` |
| `string SaveLayout()` | `string` |
| `void SaveLayoutToFile(string aFileName)` | `void` |
| `void SaveLayoutToStream(Stream aStream)` | `void` |
| `void ShowBackstage()` | `void` |
| `void UpdateCommands()` | `void` |

