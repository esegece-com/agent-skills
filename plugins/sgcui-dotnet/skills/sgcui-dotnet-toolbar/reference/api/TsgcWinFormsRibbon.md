# TsgcWinFormsRibbon

namespace: esegece.sgcToolbar
assembly: esegece.sgcToolbar.WinForms
host: WinForms
delphi: TsgcVCLRibbon, TsgcFMXRibbon (unit sgcToolbar_Ribbon_VCL)

Add `using esegece.sgcToolbar;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `uint AccentColor { get; set; }` | `uint` |
| `int ActiveTab { get; set; }` | `int` |
| `string ApplicationButtonCaption { get; set; }` | `string` |
| `ContextMenuStrip ApplicationMenu { get; set; }` | `ContextMenuStrip` |
| `TsgcWinFormsRibbonBackstage Backstage { get; }` | `TsgcWinFormsRibbonBackstage` |
| `TsgcRibbonBackstageCommands BackstageCommands { get; }` | [TsgcRibbonBackstageCommands](../types/TsgcRibbonBackstageCommands.md) |
| `IList<TsgcWinFormsRibbonBackstagePage> BackstagePages { get; }` | `IList<TsgcWinFormsRibbonBackstagePage>` |
| `bool BackstageVisible { get; }` | `bool` |
| `TsgcRibbonController Controller { get; }` | [TsgcRibbonController](../types/TsgcRibbonController.md) |
| `DockStyle Dock { get; set; }` | `DockStyle` |
| `uint FrameCount { get; }` | `uint` |
| `ImageList Images { get; set; }` | `ImageList` |
| `TsgcRibbonKeyTipMode KeyTipMode { get; }` | [TsgcRibbonKeyTipMode](../types/TsgcRibbonKeyTipMode.md) |
| `ImageList LargeImages { get; set; }` | `ImageList` |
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
| `ContextMenuStrip OpenMenu { get; }` | `ContextMenuStrip` |
| `uint OverlayFrameCount { get; }` | `uint` |
| `TsgcWinFormsRibbonPopup Popup { get; }` | [TsgcWinFormsRibbonPopup](../types/TsgcWinFormsRibbonPopup.md) |
| `ContextMenuStrip QATMenu { get; }` | `ContextMenuStrip` |
| `TsgcRibbonQATPosition QATPosition { get; set; }` | [TsgcRibbonQATPosition](../types/TsgcRibbonQATPosition.md) |
| `TsgcRibbonQATItems QuickAccess { get; }` | [TsgcRibbonQATItems](../types/TsgcRibbonQATItems.md) |
| `bool ShowApplicationButton { get; set; }` | `bool` |
| `bool ShowQAT { get; set; }` | `bool` |
| `bool TabStop { get; set; }` | `bool` |
| `TsgcRibbonTabs Tabs { get; }` | [TsgcRibbonTabs](../types/TsgcRibbonTabs.md) |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](../types/TsgcUITheme.md) |
| `bool WheelChangesTab { get; set; }` | `bool` |

## Methods

| Method | Returns |
| --- | --- |
| `TsgcWinFormsRibbonBackstagePage AddBackstagePage(string aText)` | `TsgcWinFormsRibbonBackstagePage` |
| `Point ClientToLogical(Point aPoint)` | `Point` |
| `void ClosePopups()` | `void` |
| `int CommandCount()` | `int` |
| `void ContentChanged()` | `void` |
| `void EndEdit(bool aCommit)` | `void` |
| `bool ExecuteCommand(int aIndex)` | `bool` |
| `TsgcUIAccElement GetAccRoot()` | [TsgcUIAccElement](../types/TsgcUIAccElement.md) |
| `bool GetCommand(int aIndex, ref TsgcUICommandInfo aInfo)` | `bool` |
| `bool GetCommandImage(int aIndex, out TsgcUIARGBBuffer aImage)` | `bool` |
| `void HideBackstage()` | `void` |
| `TsgcRibbonHit HitAtPos(int X, int Y)` | [TsgcRibbonHit](../types/TsgcRibbonHit.md) |
| `bool KeyTipAltChar(char aChar)` | `bool` |
| `bool KeyTipAltTap()` | `bool` |
| `void LoadLayout(string aJSON)` | `void` |
| `void LoadLayoutFromFile(string aFileName)` | `void` |
| `void LoadLayoutFromStream(Stream aStream)` | `void` |
| `Rectangle LogicalToClient(Rectangle aRect)` | `Rectangle` |
| `void OverlayChanged()` | `void` |
| `bool RenderPrint(TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale)` | `bool` |
| `string SaveLayout()` | `string` |
| `void SaveLayoutToFile(string aFileName)` | `void` |
| `void SaveLayoutToStream(Stream aStream)` | `void` |
| `void ShowBackstage()` | `void` |
| `void UpdateCommands()` | `void` |

