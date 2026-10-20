# TsgcAvaloniaRibbon

namespace: esegece.sgcToolbar
assembly: esegece.sgcToolbar.Avalonia
host: Avalonia
delphi: TsgcVCLRibbon, TsgcFMXRibbon (unit sgcToolbar_Ribbon_VCL)

Add `using esegece.sgcToolbar;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## XAML

Declare the namespace on the root element of the `.axaml` file, then the control:

```xml
xmlns:sgc="https://www.esegece.com/sgcui"

<sgc:TsgcAvaloniaRibbon x:Name="AvaloniaRibbon1" />
```

Properties listed below can be set as XAML attributes when their type has a
text form (numbers, strings, booleans, enums); the others are set in code.

## Bindable properties

Avalonia properties, the targets of bindings, styles and animations:

| Field | Property type | Owner |
| --- | --- | --- |
| `AccentColorProperty` | `uint` | `TsgcAvaloniaRibbon` |
| `ActiveTabProperty` | `int` | `TsgcAvaloniaRibbon` |
| `ApplicationButtonCaptionProperty` | `string` | `TsgcAvaloniaRibbon` |
| `MinimizedProperty` | `bool` | `TsgcAvaloniaRibbon` |
| `QATPositionProperty` | `TsgcRibbonQATPosition` | `TsgcAvaloniaRibbon` |
| `ShowApplicationButtonProperty` | `bool` | `TsgcAvaloniaRibbon` |
| `ShowQATProperty` | `bool` | `TsgcAvaloniaRibbon` |
| `ThemeProperty` | `TsgcUITheme` | `TsgcAvaloniaRibbon` |
| `WheelChangesTabProperty` | `bool` | `TsgcAvaloniaRibbon` |

## Properties

| Property | Type |
| --- | --- |
| `uint AccentColor { get; set; }` | `uint` |
| `int ActiveTab { get; set; }` | `int` |
| `string ApplicationButtonCaption { get; set; }` | `string` |
| `ContextMenu ApplicationMenu { get; set; }` | `ContextMenu` |
| `TsgcAvaloniaRibbonBackstage Backstage { get; }` | `TsgcAvaloniaRibbonBackstage` |
| `TsgcAvaloniaRibbonDeclarations<TsgcAvaloniaRibbonBackstageCommand> BackstageCommands { get; }` | [TsgcAvaloniaRibbonDeclarations<TsgcAvaloniaRibbonBackstageCommand>](../types/TsgcAvaloniaRibbonDeclarations`1.md) |
| `bool BackstageInOverlay { get; }` | `bool` |
| `ObservableCollection<TsgcAvaloniaRibbonBackstagePage> BackstagePages { get; }` | `ObservableCollection<TsgcAvaloniaRibbonBackstagePage>` |
| `bool BackstageVisible { get; }` | `bool` |
| `TsgcRibbonController Controller { get; }` | [TsgcRibbonController](../types/TsgcRibbonController.md) |
| `TsgcRibbonItem EditItem { get; }` | [TsgcRibbonItem](../types/TsgcRibbonItem.md) |
| `bool Editing { get; }` | `bool` |
| `uint FrameCount { get; }` | `uint` |
| `TopLevel HookedTopLevel { get; }` | `TopLevel` |
| `IList<IImage> Images { get; set; }` | `IList<IImage>` |
| `TextBox InPlaceEdit { get; }` | `TextBox` |
| `TsgcRibbonKeyTipMode KeyTipMode { get; }` | [TsgcRibbonKeyTipMode](../types/TsgcRibbonKeyTipMode.md) |
| `IList<IImage> LargeImages { get; set; }` | `IList<IImage>` |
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
| `TsgcAvaloniaRibbonPopup Popup { get; }` | [TsgcAvaloniaRibbonPopup](../types/TsgcAvaloniaRibbonPopup.md) |
| `bool PopupOpen { get; }` | `bool` |
| `ContextMenu QATMenu { get; }` | `ContextMenu` |
| `TsgcRibbonQATPosition QATPosition { get; set; }` | [TsgcRibbonQATPosition](../types/TsgcRibbonQATPosition.md) |
| `TsgcRibbonQATItems QuickAccess { get; }` | [TsgcRibbonQATItems](../types/TsgcRibbonQATItems.md) |
| `string QuickAccessNames { get; set; }` | `string` |
| `bool ShowApplicationButton { get; set; }` | `bool` |
| `bool ShowQAT { get; set; }` | `bool` |
| `TsgcAvaloniaRibbonDeclarations<TsgcAvaloniaRibbonTab> Tabs { get; }` | [TsgcAvaloniaRibbonDeclarations<TsgcAvaloniaRibbonTab>](../types/TsgcAvaloniaRibbonDeclarations`1.md) |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](../types/TsgcUITheme.md) |
| `bool WheelChangesTab { get; set; }` | `bool` |

## Methods

| Method | Returns |
| --- | --- |
| `TsgcAvaloniaRibbonBackstagePage AddBackstagePage(string aText)` | `TsgcAvaloniaRibbonBackstagePage` |
| `void ApplyDeclarations()` | `void` |
| `void BeginInit()` | `void` |
| `Point ClientToLogical(Point aPoint)` | `Point` |
| `void ClosePopups()` | `void` |
| `int CommandCount()` | `int` |
| `void ContentChanged()` | `void` |
| `void EndEdit(bool aCommit)` | `void` |
| `void EndInit()` | `void` |
| `void ExecuteBackstageCommand(int aIndex)` | `void` |
| `bool ExecuteCommand(int aIndex)` | `bool` |
| `TsgcUIAccElement GetAccRoot()` | [TsgcUIAccElement](../types/TsgcUIAccElement.md) |
| `bool GetCommand(int aIndex, ref TsgcUICommandInfo aInfo)` | `bool` |
| `bool GetCommandImage(int aIndex, out TsgcUIARGBBuffer aImage)` | `bool` |
| `bool HandleWindowKey(Key aKey, KeyModifiers aModifiers, bool aKeyDown)` | `bool` |
| `void HideBackstage()` | `void` |
| `TsgcRibbonHit HitAtPos(double X, double Y)` | [TsgcRibbonHit](../types/TsgcRibbonHit.md) |
| `bool HitTest(Point point)` | `bool` |
| `Rect ItemRect(TsgcRibbonItem aItem)` | `Rect` |
| `bool KeyTipAltChar(char aChar)` | `bool` |
| `bool KeyTipAltTap()` | `bool` |
| `void LoadLayout(string aJSON)` | `void` |
| `void LoadLayoutFromFile(string aFileName)` | `void` |
| `void LoadLayoutFromStream(Stream aStream)` | `void` |
| `Rect LogicalToClient(Rect aRect)` | `Rect` |
| `Rect ModelToClient(TsgcUIRect aRect)` | `Rect` |
| `void OverlayChanged()` | `void` |
| `void Render(DrawingContext context)` | `void` |
| `bool RenderPrint(TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale)` | `bool` |
| `string SaveLayout()` | `string` |
| `void SaveLayoutToFile(string aFileName)` | `void` |
| `void SaveLayoutToStream(Stream aStream)` | `void` |
| `void ShowBackstage()` | `void` |
| `void UpdateCommands()` | `void` |

