# TsgcAvaloniaNavigationTabs

namespace: esegece.sgcNavigation
assembly: esegece.sgcNavigation.Avalonia
host: Avalonia
delphi: TsgcVCLNavigationTabs, TsgcFMXNavigationTabs (unit sgcNavigation_Tabs_VCL)

Add `using esegece.sgcNavigation;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcNavigation_Tabs_VCL

**TsgcVCLNavigationTabs** is the VCL tab strip, for Windows, Win32 and Win64, every Delphi version. It owns a TsgcNavigationTabsModel and its controller, publishes the properties of the model and paints it with the same renderer as the FireMonkey and .NET strips. Every tab can show a page: the **Control** of the active tab is shown and the controls of the other tabs are hidden. The strip is on the **SGC Navigation** palette page and is aligned to the top by default. See Tabs for the layout and the keyboard.

### Example

```csharp
using System.Windows.Forms;
using esegece.sgcNavigation;

public partial class MainForm : Form
{
    private TsgcWinFormsNavigationTabs FTabs;

    private void CreateTabs(Panel aOrders, Panel aCustomers)
    {
        FTabs = new TsgcWinFormsNavigationTabs();
        FTabs.Dock = DockStyle.Top;
        FTabs.ShowListButton = true;
        FTabs.CloseButtons = TsgcNavigationTabCloseButtons.tcbHover;

        TsgcNavigationTab oTab = FTabs.Tabs.AddTab("Orders", "O");
        oTab.Name = "orders";
        oTab.Control = aOrders;
        oTab = FTabs.Tabs.AddTab("Customers", "C");
        oTab.Name = "customers";
        oTab.Control = aCustomers;

        FTabs.ActiveIndex = 0;
        FTabs.OnTabClose = OnTabsClose;
        Controls.Add(FTabs);
    }

    private void OnTabsClose(object Sender, int aIndex, ref bool aAllow)
    {
        // a modified tab asks first
        if (FTabs.Tabs[aIndex].Modified)
            aAllow = MessageBox.Show("Discard the changes?", "Close",
                MessageBoxButtons.YesNo) == DialogResult.Yes;
    }
}
```

## XAML

Declare the namespace on the root element of the `.axaml` file, then the control:

```xml
xmlns:sgc="https://www.esegece.com/sgcui"

<sgc:TsgcAvaloniaNavigationTabs x:Name="AvaloniaNavigationTabs1" />
```

Properties listed below can be set as XAML attributes when their type has a
text form (numbers, strings, booleans, enums); the others are set in code.

## Bindable properties

Avalonia properties, the targets of bindings, styles and animations:

| Field | Property type | Owner |
| --- | --- | --- |
| `AccentColorProperty` | `uint` | `TsgcAvaloniaNavigationTabs` |
| `ActiveIndexProperty` | `int` | `TsgcAvaloniaNavigationTabs` |
| `CloseButtonsProperty` | `TsgcNavigationTabCloseButtons` | `TsgcAvaloniaNavigationTabs` |
| `HandleCloseShortcutsProperty` | `bool` | `TsgcAvaloniaNavigationTabs` |
| `ShowListButtonProperty` | `bool` | `TsgcAvaloniaNavigationTabs` |
| `ShowNewButtonProperty` | `bool` | `TsgcAvaloniaNavigationTabs` |
| `TabMaxWidthProperty` | `int` | `TsgcAvaloniaNavigationTabs` |
| `TabMinWidthProperty` | `int` | `TsgcAvaloniaNavigationTabs` |
| `TabSizingProperty` | `TsgcNavigationTabSizing` | `TsgcAvaloniaNavigationTabs` |
| `ThemeProperty` | `TsgcUITheme` | `TsgcAvaloniaNavigationTabs` |

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `uint AccentColor { get; set; }` | `uint` | The theme of the strip, see Themes. AccentColor 0 (default) uses the accent of the theme. |
| `int ActiveIndex { get; set; }` | `int` | The active tab, -1 when none (default). Assigning it in code fires OnTabChange when the active tab changes, the same as a click or SelectTab. |
| `TsgcNavigationTabCloseButtons CloseButtons { get; set; }` | [TsgcNavigationTabCloseButtons](../types/TsgcNavigationTabCloseButtons.md) | When a closable tab shows its close button: tcbAlways (default), tcbActive on the active tab only, tcbHover on the active tab and the tab under the cursor. |
| `TsgcNavigationTabsController Controller { get; }` | [TsgcNavigationTabsController](../types/TsgcNavigationTabsController.md) | Public. The tab strip model, also usable for the headless PNG and SVG output, and the controller with the mouse and keyboard rules. |
| `uint FrameCount { get; }` | `uint` | |
| `bool HandleCloseShortcuts { get; set; }` | `bool` | Ctrl+W and Ctrl+F4 close the active tab while the strip has the focus. |
| `IList<IImage> Images { get; set; }` | `IList<IImage>` | The image list of the ImageIndex of the tabs. |
| `ContextMenu ListMenu { get; }` | `ContextMenu` | Public. The popup menu of the last list, nil before the first one. |
| `int MaxFPS { get; set; }` | `int` | |
| `TsgcNavigationTabsModel Model { get; }` | [TsgcNavigationTabsModel](../types/TsgcNavigationTabsModel.md) | Public. The tab strip model, also usable for the headless PNG and SVG output, and the controller with the mouse and keyboard rules. |
| `TsgcUINotifyEvent OnNewTab { get; set; }` | [TsgcUINotifyEvent](../types/TsgcUINotifyEvent.md) | The new tab button was clicked. Add the tab in the handler. |
| `TsgcUINotifyEvent OnTabChange { get; set; }` | [TsgcUINotifyEvent](../types/TsgcUINotifyEvent.md) | The active tab changed, by a click, SelectTab or an assignment to ActiveIndex. |
| `TsgcNavigationTabCloseEvent OnTabClose { get; set; }` | [TsgcNavigationTabCloseEvent](../types/TsgcNavigationTabCloseEvent.md) | A tab is about to close by its close button, a middle click, Delete or Ctrl+W. Set aAllow to False to keep it. The Control of the tab is not freed. |
| `TsgcNavigationTabMovedEvent OnTabMoved { get; set; }` | [TsgcNavigationTabMovedEvent](../types/TsgcNavigationTabMovedEvent.md) | A tab was moved by a drag or by Ctrl+Shift+PgUp and PgDn. |
| `TsgcAvaloniaNavigationTabTearOffEvent OnTabTearOff { get; set; }` | [TsgcAvaloniaNavigationTabTearOffEvent](../types/TsgcAvaloniaNavigationTabTearOffEvent.md) | A tab was dragged far outside the strip. aScreenPoint is the pointer in screen coordinates. Registered edition, see Reorder, pinned tabs and tear-off. |
| `uint OverlayFrameCount { get; }` | `uint` | |
| `bool ShowListButton { get; set; }` | `bool` | Shows the list button at the right edge, default False. A click opens a popup menu with every visible tab. |
| `bool ShowNewButton { get; set; }` | `bool` | Shows the new tab button after the last tab, default True. A click fires OnNewTab. |
| `int TabMaxWidth { get; set; }` | `int` | The width range of an unpinned tab in logical pixels, 72 and 220 by default. |
| `int TabMinWidth { get; set; }` | `int` | The width range of an unpinned tab in logical pixels, 72 and 220 by default. |
| `TsgcNavigationTabSizing TabSizing { get; set; }` | [TsgcNavigationTabSizing](../types/TsgcNavigationTabSizing.md) | tsFit (default): every tab takes the width of its content and the tabs shrink in proportion when they do not fit. tsShrink: every tab has the same width. tsScroll: the tabs keep their width and scroll. |
| `TsgcNavigationTabs Tabs { get; }` | [TsgcNavigationTabs](../types/TsgcNavigationTabs.md) | The tabs, a collection of TsgcNavigationTab: Caption, Glyph, ImageIndex, Hint, Closable (default True), Pinned, Modified, Visible, Enabled, Tag, Name and Control. Tabs.AddTab(aCaption, aGlyph) adds a tab and returns it, Tabs.IndexOfName(aName) finds one. The Hint of a tab is shown as a tooltip while the mouse is over the tab, when ShowHint is True. |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](../types/TsgcUITheme.md) | The theme of the strip, see Themes. AccentColor 0 (default) uses the accent of the theme. |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `Point ClientToLogical(Point aPoint)` | `Point` | |
| `void ContentChanged()` | `void` | |
| `TsgcUIAccElement GetAccRoot()` | [TsgcUIAccElement](../types/TsgcUIAccElement.md) | |
| `bool HitTest(Point point)` | `bool` | |
| `bool LoadLayout(string aJSON)` | `bool` | Applies a SaveLayout text to the tabs with those names, False when the text is not valid. Registered edition. |
| `Rect LogicalToClient(Rect aRect)` | `Rect` | |
| `void OverlayChanged()` | `void` | |
| `void Render(DrawingContext context)` | `void` | |
| `bool RenderPrint(TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale)` | `bool` | |
| `string SaveLayout()` | `string` | The order, the pinned state and the active tab as JSON. Only tabs with a Name are written. Registered edition. |

