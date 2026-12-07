# TsgcAvaloniaRibbon

namespace: esegece.sgcToolbar
assembly: esegece.sgcToolbar.Avalonia
host: Avalonia
delphi: TsgcVCLRibbon, TsgcFMXRibbon (unit sgcToolbar_Ribbon_VCL)

Add `using esegece.sgcToolbar;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcToolbar_Ribbon_VCL

**TsgcVCLRibbon** is the VCL ribbon, Windows only: an Office style command bar with tabs, groups that adapt to the width, galleries, a Quick Access Toolbar, KeyTips, a minimized mode and a backstage. It is aligned to the top by default and paints its model through the sgcUICore VCL control base. See Ribbon overview.

The Ribbon is not part of the Community edition (SGC_TOOLBAR_ADVANCED): its units compile empty and the ribbon components are not registered. In .NET the Community packages have no ribbon classes. See Editions.

### Height

The height is forced from **Model.PreferredHeight**: 158 logical pixels with the QAT row, 132 without it and 52 when minimized (QAT and tab rows), multiplied by the scale of the monitor. Any other height is ignored.

### Keyboard and KeyTips

The ribbon chains the WindowProc of its parent form, with no global hook and no Application.OnMessage: a tap of Alt or F10 shows the KeyTips, and Alt plus a letter runs the KeyTip directly. A TMainMenu of the form takes precedence, it keeps the Alt tap and the letters it claims. The mouse never takes the focus. See KeyTips.

### Example

```csharp
using System.Windows.Forms;
using esegece.sgcToolbar;

public class MainForm : Form
{
  private readonly TsgcWinFormsRibbon FRibbon = new TsgcWinFormsRibbon();

  public MainForm()
  {
    Controls.Add(FRibbon);            // Dock is Top
    TsgcRibbonTab oTab = FRibbon.Tabs.Add();
    oTab.Caption = "Home";
    TsgcRibbonGroup oGroup = oTab.Groups.Add();
    oGroup.Caption = "Clipboard";
    TsgcRibbonItem oItem = oGroup.Items.Add();
    oItem.Name = "Paste";
    oItem.Caption = "Paste";
    oItem.ImageIndex = 0;
    FRibbon.QuickAccess.Add().ItemName = "Paste";
    FRibbon.OnItemClick += (Sender, aItem) => Text = aItem.Name;
  }
}
```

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

| Property | Type | Description |
| --- | --- | --- |
| `uint AccentColor { get; set; }` | `uint` | Colour of the application button, the selected tab underline and the focus ring, as $AARRGGBB. 0 (default) uses the accent of the theme. |
| `int ActiveTab { get; set; }` | `int` | Index of the selected tab. Default 0. A hidden tab is skipped and the first visible tab is shown. |
| `string ApplicationButtonCaption { get; set; }` | `string` | Caption of the application button. Default 'File'. |
| `ContextMenu ApplicationMenu { get; set; }` | `ContextMenu` | Shown below the application button when the ribbon has no backstage commands and no backstage pages. |
| `TsgcAvaloniaRibbonBackstage Backstage { get; }` | `TsgcAvaloniaRibbonBackstage` | The backstage shown by the application button. See TsgcVCLRibbonBackstage. |
| `TsgcAvaloniaRibbonDeclarations<TsgcAvaloniaRibbonBackstageCommand> BackstageCommands { get; }` | [TsgcAvaloniaRibbonDeclarations<TsgcAvaloniaRibbonBackstageCommand>](../types/TsgcAvaloniaRibbonDeclarations`1.md) | The commands of the left strip of the backstage. See Backstage. |
| `bool BackstageInOverlay { get; }` | `bool` | |
| `ObservableCollection<TsgcAvaloniaRibbonBackstagePage> BackstagePages { get; }` | `ObservableCollection<TsgcAvaloniaRibbonBackstagePage>` | |
| `bool BackstageVisible { get; }` | `bool` | |
| `TsgcRibbonController Controller { get; }` | [TsgcRibbonController](../types/TsgcRibbonController.md) | The neutral input state machine (KeyTip mode, hot, pressed and focused element). |
| `TsgcRibbonItem EditItem { get; }` | [TsgcRibbonItem](../types/TsgcRibbonItem.md) | |
| `bool Editing { get; }` | `bool` | The in-place editor of edit and combo box items, and whether it is open. |
| `uint FrameCount { get; }` | `uint` | |
| `TopLevel HookedTopLevel { get; }` | `TopLevel` | |
| `IList<IImage> Images { get; set; }` | `IList<IImage>` | Small images (16 x 16) of ImageIndex. Every image is converted once to ARGB and cached per size until the list changes. |
| `TextBox InPlaceEdit { get; }` | `TextBox` | |
| `TsgcRibbonKeyTipMode KeyTipMode { get; }` | [TsgcRibbonKeyTipMode](../types/TsgcRibbonKeyTipMode.md) | |
| `IList<IImage> LargeImages { get; set; }` | `IList<IImage>` | Large images (32 x 32) of LargeImageIndex and of the gallery cells. Without it the large icons are scaled up from Images. See Images. |
| `int MaxFPS { get; set; }` | `int` | |
| `bool Minimized { get; set; }` | `bool` | Shows only the QAT and the tab row. Default False. See Minimize. |
| `TsgcRibbonModel Model { get; }` | [TsgcRibbonModel](../types/TsgcRibbonModel.md) | The model of the ribbon. See TsgcRibbonModel. |
| `TsgcUINotifyEvent OnApplicationButtonClick { get; set; }` | [TsgcUINotifyEvent](../types/TsgcUINotifyEvent.md) | |
| `TsgcRibbonBackstageCommandEvent OnBackstageCommand { get; set; }` | [TsgcRibbonBackstageCommandEvent](../types/TsgcRibbonBackstageCommandEvent.md) | |
| `TsgcRibbonGroupEvent OnDialogLauncherClick { get; set; }` | [TsgcRibbonGroupEvent](../types/TsgcRibbonGroupEvent.md) | |
| `TsgcRibbonGalleryItemEvent OnGalleryItemClick { get; set; }` | [TsgcRibbonGalleryItemEvent](../types/TsgcRibbonGalleryItemEvent.md) | |
| `TsgcRibbonItemEvent OnItemClick { get; set; }` | [TsgcRibbonItemEvent](../types/TsgcRibbonItemEvent.md) | |
| `TsgcRibbonItemEvent OnItemTextChange { get; set; }` | [TsgcRibbonItemEvent](../types/TsgcRibbonItemEvent.md) | |
| `TsgcUINotifyEvent OnMinimizedChange { get; set; }` | [TsgcUINotifyEvent](../types/TsgcUINotifyEvent.md) | |
| `TsgcUINotifyEvent OnQATChange { get; set; }` | [TsgcUINotifyEvent](../types/TsgcUINotifyEvent.md) | |
| `TsgcUINotifyEvent OnTabChange { get; set; }` | [TsgcUINotifyEvent](../types/TsgcUINotifyEvent.md) | |
| `ContextMenu OpenMenu { get; }` | `ContextMenu` | |
| `uint OverlayFrameCount { get; }` | `uint` | |
| `TsgcAvaloniaRibbonPopup Popup { get; }` | [TsgcAvaloniaRibbonPopup](../types/TsgcAvaloniaRibbonPopup.md) | The popup window of collapsed groups, the minimized tab and the gallery dropdown, nil before the first popup. |
| `bool PopupOpen { get; }` | `bool` | |
| `ContextMenu QATMenu { get; }` | `ContextMenu` | The QAT customize menu, nil before the first one. |
| `TsgcRibbonQATPosition QATPosition { get; set; }` | [TsgcRibbonQATPosition](../types/TsgcRibbonQATPosition.md) | rqpAbove (default) or rqpBelow the ribbon. |
| `TsgcRibbonQATItems QuickAccess { get; }` | [TsgcRibbonQATItems](../types/TsgcRibbonQATItems.md) | The items of the Quick Access Toolbar, by item Name. See Quick Access Toolbar. |
| `string QuickAccessNames { get; set; }` | `string` | |
| `bool ShowApplicationButton { get; set; }` | `bool` | Shows the application button at the left of the tab row. Default True. |
| `bool ShowQAT { get; set; }` | `bool` | Shows the Quick Access Toolbar row. Default True. |
| `TsgcAvaloniaRibbonDeclarations<TsgcAvaloniaRibbonTab> Tabs { get; }` | [TsgcAvaloniaRibbonDeclarations<TsgcAvaloniaRibbonTab>](../types/TsgcAvaloniaRibbonDeclarations`1.md) | The tabs, in display order. See TsgcRibbonTab. |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](../types/TsgcUITheme.md) | utDefault (default, follows the application theme), utLight, utDark, utHighContrast or utCustom. See Themes. |
| `bool WheelChangesTab { get; set; }` | `bool` | The mouse wheel over the tab row selects the previous or the next tab. Default True. |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `TsgcAvaloniaRibbonBackstagePage AddBackstagePage(string aText)` | `TsgcAvaloniaRibbonBackstagePage` | |
| `void ApplyDeclarations()` | `void` | |
| `void BeginInit()` | `void` | |
| `Point ClientToLogical(Point aPoint)` | `Point` | |
| `void ClosePopups()` | `void` | Closes the popup and the in-place editor. |
| `int CommandCount()` | `int` | |
| `void ContentChanged()` | `void` | |
| `void EndEdit(bool aCommit)` | `void` | Ends the in-place editor; aCommit sets the item Text and fires OnItemTextChange. |
| `void EndInit()` | `void` | |
| `void ExecuteBackstageCommand(int aIndex)` | `void` | |
| `bool ExecuteCommand(int aIndex)` | `bool` | |
| `TsgcUIAccElement GetAccRoot()` | [TsgcUIAccElement](../types/TsgcUIAccElement.md) | |
| `bool GetCommand(int aIndex, ref TsgcUICommandInfo aInfo)` | `bool` | |
| `bool GetCommandImage(int aIndex, out TsgcUIARGBBuffer aImage)` | `bool` | |
| `bool HandleWindowKey(Key aKey, KeyModifiers aModifiers, bool aKeyDown)` | `bool` | |
| `void HideBackstage()` | `void` | Runs the application button action: the backstage when it has commands or pages, otherwise ApplicationMenu. |
| `TsgcRibbonHit HitAtPos(double X, double Y)` | [TsgcRibbonHit](../types/TsgcRibbonHit.md) | The element at a client point: application button, tab, item, dropdown part, gallery cell or arrow, launcher, collapsed group, QAT item, customize button, minimize button, scroll button or KeyTip. |
| `bool HitTest(Point point)` | `bool` | |
| `Rect ItemRect(TsgcRibbonItem aItem)` | `Rect` | |
| `bool KeyTipAltChar(char aChar)` | `bool` | |
| `bool KeyTipAltTap()` | `bool` | |
| `void LoadLayout(string aJSON)` | `void` | The user layout as JSON: minimized, QAT position, active tab and QAT items. Also SaveLayoutToFile, LoadLayoutFromFile, SaveLayoutToStream and LoadLayoutFromStream. See Layout persistence. |
| `void LoadLayoutFromFile(string aFileName)` | `void` | |
| `void LoadLayoutFromStream(Stream aStream)` | `void` | |
| `Rect LogicalToClient(Rect aRect)` | `Rect` | |
| `Rect ModelToClient(TsgcUIRect aRect)` | `Rect` | |
| `void OverlayChanged()` | `void` | |
| `void Render(DrawingContext context)` | `void` | |
| `bool RenderPrint(TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale)` | `bool` | |
| `string SaveLayout()` | `string` | The user layout as JSON: minimized, QAT position, active tab and QAT items. Also SaveLayoutToFile, LoadLayoutFromFile, SaveLayoutToStream and LoadLayoutFromStream. See Layout persistence. |
| `void SaveLayoutToFile(string aFileName)` | `void` | |
| `void SaveLayoutToStream(Stream aStream)` | `void` | |
| `void ShowBackstage()` | `void` | Runs the application button action: the backstage when it has commands or pages, otherwise ApplicationMenu. |
| `void UpdateCommands()` | `void` | |

