# TsgcWinFormsNavigationTabbedForm

namespace: esegece.sgcNavigation
assembly: esegece.sgcNavigation.WinForms
host: WinForms
delphi: TsgcVCLNavigationTabbedForm, TsgcFMXNavigationTabbedForm (unit sgcNavigation_TabbedForm_VCL)

Add `using esegece.sgcNavigation;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcNavigation_TabbedForm_VCL

**TsgcVCLNavigationTabbedForm** gives a VCL form a browser style window: the document tabs sit in the title bar, between the window icon and the caption buttons. Drop it on a form that has a TsgcVCLNavigationTabs and link the strip with **Tabs**. The component is a themed window frame: it removes the native caption, keeps the native resize borders, the shadow, the system menu and the Windows 11 snap layouts, and paints a themed title bar that follows the theme of the application. The strip is moved into the title bar while the frame is applied and goes back to the place it was designed in when the frame is removed. See Window frame for what the frame does and its limits.

The component is non visual, for Windows, Win32 and Win64, every Delphi version, and it is on the **SGC Navigation** palette page. One tabbed form per form: the owner must be the form.

### Title bar layout

- The title bar is 40 logical pixels high by default. The tab strip fills it below a band of 6 logical pixels at the top. That band resizes the window, and drags it while the window is maximized.
- The tabs, their close glyphs, the new tab button, the list button and the scroll buttons are handled by the strip. The empty strip right of the last tab drags the window, a double click on it maximizes or restores the window, and a right click shows the system menu.
- ShowCaption is False by default, so the tabs start right after the window icon. With ShowCaption True the caption of the form is painted before the tabs.
- Without **Tabs**, **Notebook** moves the internal strip of a TsgcVCLNavigationNotebook into the title bar the same way. The pages stay in the notebook.
- At design time, with Enabled False, or without DWM composition, the native frame is kept and the strip stays where it was placed on the form.

### Tear-off

Tear-off is part of the Registered edition (SGC_NAVIGATION_ADVANCED), like the tear-off of the tabs, and works with Tabs only, while the frame is applied. When a tab is dragged off the strip, the tabs fire OnTabTearOff and then the frame acts as **TearOffMode** says:

- **ttmNone**: nothing more.
- **ttmEvent** (default): a tab dropped on the title bar of another tabbed form moves to that form at the drop position. Anything else is left to the OnTabTearOff handler of the tabs.
- **ttmNewForm**: as ttmEvent, and a tab dropped anywhere else fires **OnCreateTearOffForm**. The tab moves to the returned form, which is shown under the pointer and follows the mouse while the button is held. Released over the title bar of another tabbed form, its tabs move there and the new form is closed.

The emptied torn off form is closed with Close, so set Action to caFree in its OnClose to free it. The Community edition keeps the frame and the tabs in the title bar, without tear-off.

### Example

A browser style form: the tab strip goes into the title bar, the new tab button adds a page, and a tab dragged away from the window opens in a new window of the same class.

The same form in WinForms, see .NET Tabbed form:

```csharp
using System.Drawing;
using System.Windows.Forms;
using esegece.sgcNavigation;

public class BrowserForm : Form
{
    private TsgcWinFormsNavigationTabs FTabs;
    private TsgcWinFormsNavigationTabbedForm FFrame;

    // aTornOff: an empty form that receives a torn off tab
    public BrowserForm(bool aTornOff)
    {
        Text = "Browser";
        Size = new Size(900, 600);

        // the tab strip of the form
        FTabs = new TsgcWinFormsNavigationTabs();
        FTabs.Dock = DockStyle.Top;
        FTabs.OnNewTab = OnTabsNewTab;
        Controls.Add(FTabs);
        if (!aTornOff)
            OnTabsNewTab(this);

        // the frame moves the strip into the title bar
        FFrame = new TsgcWinFormsNavigationTabbedForm(this);
        FFrame.Tabs = FTabs;
        FFrame.TearOffMode = TsgcWinFormsNavigationTearOffMode.ttmNewForm;
        FFrame.CreateTearOffForm += OnCreateTearOffForm;
    }

    private void OnTabsNewTab(object Sender)
    {
        Panel oPage = new Panel();
        oPage.Dock = DockStyle.Fill;
        Controls.Add(oPage);
        oPage.BringToFront();

        TsgcNavigationTab oTab = FTabs.Tabs.AddTab("Page " + (FTabs.Tabs.Count + 1));
        oTab.Control = oPage;
        FTabs.ActiveIndex = FTabs.Tabs.Count - 1;
    }

    private void OnCreateTearOffForm(object sender,
        TsgcWinFormsNavigationCreateTearOffFormEventArgs e)
    {
        // the frame moves the tab to this form and shows it under the pointer
        e.Form = new BrowserForm(true);
    }
}
```

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `TsgcUIFrameCaptionAlignment CaptionAlignment { get; set; }` | [TsgcUIFrameCaptionAlignment](../types/TsgcUIFrameCaptionAlignment.md) | fcaLeft (default) or fcaCenter. |
| `bool Enabled { get; set; }` | `bool` | Applies the themed frame, default True. False keeps the native frame. |
| `Form Form { get; set; }` | `Form` | Public. The owner form, the framework neutral title bar model (TsgcUIFormFrameModel) and the title bar control, nil while the frame is not applied. |
| `bool Hooked { get; }` | `bool` | |
| `TsgcUIFormFrameModel Model { get; }` | [TsgcUIFormFrameModel](../types/TsgcUIFormFrameModel.md) | Public. The owner form, the framework neutral title bar model (TsgcUIFormFrameModel) and the title bar control, nil while the frame is not applied. |
| `bool ShowCaption { get; set; }` | `bool` | Paints the caption of the form, default False for the tabbed form. |
| `bool ShowIcon { get; set; }` | `bool` | Paints the window icon at the left of the title bar, default True. A click on the icon shows the system menu. |
| `ISite Site { get; set; }` | `ISite` | |
| `TsgcWinFormsNavigationTabs Tabs { get; set; }` | `TsgcWinFormsNavigationTabs` | The TsgcVCLNavigationTabs of the form that moves into the title bar. |
| `TsgcWinFormsNavigationTearOffMode TearOffMode { get; set; }` | [TsgcWinFormsNavigationTearOffMode](../types/TsgcWinFormsNavigationTearOffMode.md) | What a tab dragged off the strip does, see Tear-off below. ttmNone, ttmEvent (default) or ttmNewForm. Registered edition. |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](../types/TsgcUITheme.md) | The theme of the title bar. utDefault (default) follows the application theme, see Themes. |
| `TsgcWinFormsFormTitleBar TitleBar { get; }` | [TsgcWinFormsFormTitleBar](../types/TsgcWinFormsFormTitleBar.md) | Public. The owner form, the framework neutral title bar model (TsgcUIFormFrameModel) and the title bar control, nil while the frame is not applied. |
| `int TitleBarHeight { get; set; }` | `int` | The height of the title bar in logical pixels, 40 by default for the tabbed form. |

## Events

| Event | Handler | Description |
| --- | --- | --- |
| `CreateTearOffForm` | `EventHandler<TsgcWinFormsNavigationCreateTearOffFormEventArgs>` | |
| `HitTest` | `EventHandler<TsgcWinFormsFormFrameHitTestEventArgs>` | |
| `PaintTitleBar` | `EventHandler<TsgcWinFormsFormFramePaintEventArgs>` | |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `bool ExecuteButton(TsgcUIFrameButton aButton)` | `bool` | |
| `TsgcUIFrameHit HitTestAt(Point aScreen)` | [TsgcUIFrameHit](../types/TsgcUIFrameHit.md) | |
| `int InsertIndexAt(Point aScreen)` | `int` | The index a tab dropped at a screen point gets in Tabs. |
| `bool MoveTab(int aIndex, TsgcWinFormsNavigationTabbedForm aTarget, int aInsertIndex)` | `bool` | Moves the tab aIndex of Tabs to the Tabs of another tabbed form at aInsertIndex (-1 adds it at the end) and activates it there. The tab keeps its caption, glyph, image index, hint, state, colour, tag and name. Its Control is parented where the pages of the target are, or on the target form, and when the source form owned it, the control and its children become owned by the target form. Event handlers of the page keep pointing at the source form. True when the tab was moved. |
| `void ShowSystemMenu(Point aScreen)` | `void` | |
| `bool StripContains(Point aScreen)` | `bool` | |
| `bool TabsHitTest(int aX, int aY)` | `bool` | |
| `bool TearOff(int aIndex, Point aScreenPoint)` | `bool` | |

