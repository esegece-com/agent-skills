# TsgcWinFormsRibbonForm

namespace: esegece.sgcToolbar
assembly: esegece.sgcToolbar.WinForms
host: WinForms
delphi: TsgcVCLRibbonForm, TsgcFMXRibbonForm (unit sgcToolbar_RibbonForm_VCL)

Add `using esegece.sgcToolbar;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcToolbar_RibbonForm_VCL

**TsgcVCLRibbonForm** is the Office style window frame of a form with a TsgcVCLRibbon, Windows only. It replaces the native caption of its owner form with a themed title bar that shows the window icon, the Quick Access Toolbar of the ribbon, the caption centred on the window and the minimize, maximize and close buttons. The ribbon stays aligned to the top right below the title bar, and the title bar takes the colour of the tab row of the ribbon theme, so the title bar and the ribbon look like one surface. Drop it on the form and assign the ribbon to **Ribbon**: no other code is needed.

The ribbon form is not part of the Community edition (SGC_TOOLBAR_ADVANCED), like the ribbon: its unit compiles empty and the component is not registered. See Editions.

### The window frame

TsgcVCLRibbonForm descends from **TsgcUIVCLFormFrame** (unit sgcUICore_FormFrame_VCL), the themed window frame of sgcUICore. The frame chains the WindowProc of the form and removes the native caption with WM_NCCALCSIZE, but keeps the native resize borders, the window shadow, the system menu and the Windows 11 snap layouts, which open when the mouse rests on the maximize button. The title bar is a child control aligned to the top of the form (TsgcUIVCLFormTitleBar) painted with the sgcUICore themes, light, dark, high contrast or the application theme. A double click on the caption maximizes or restores the window, a right click shows the system menu, and the window can be dragged by the caption and by the empty space of the hosted control.

The owner of the component must be a form, else the constructor raises an exception. Forms with a main menu (the **Menu** property) are not supported, because the menu bar belongs to the non client area that the frame removes. The ribbon replaces the main menu anyway.

### Quick Access Toolbar in the title bar

When the frame is applied, the ribbon form creates a **TsgcVCLRibbonTitleBarQAT** control and hosts it in the title bar, between the window icon and the centred caption. The control does not duplicate the ribbon logic: it sets **QATHost** of the ribbon, the ribbon model lays the QAT out in the rectangle of the control and no longer reserves its own QAT row, so the ribbon is 26 logical pixels shorter. The control paints the QAT with the ribbon renderer and passes the mouse to the ribbon controller, so the clicks, the Actions, the hover, the KeyTips, the hints, the customize menu and the accessibility bounds are the ones of the ribbon. The QAT buttons and the customize button are client area, the empty space of the control drags the window.

- With **QATPosition** rqpBelow the QAT stays below the ribbon and the title bar shows only the caption. When the user picks Show above the Ribbon in the customize menu, the QAT moves back into the title bar.
- With **ShowQAT** False the ribbon has no QAT and the title bar shows only the caption.
- With **Enabled** False, at design time, without DWM composition (Windows XP, the basic theme of Windows 7) or on a form without border, the native frame is untouched and the ribbon shows its own QAT row again.

### TsgcVCLRibbonTitleBarQAT

The QAT control of the title bar, created and hosted by the ribbon form. You do not create it yourself.

| Member | Description |
| --- | --- |
| RibbonForm, Ribbon | The ribbon form that created it and its ribbon. |
| ShowsQAT: Boolean | True while the ribbon shows its QAT in this control. |
| RibbonRect: TRect | The control in ribbon client pixels (Model.QATExternalRect of the ribbon). |
| HitAtPos(X, Y): TsgcRibbonHit | The ribbon hit of a client point of the control: a QAT button or the customize button, else Kind rhkNone. |
| FrameHitTest(aX, aY): Boolean | True over a QAT button or the customize button, False where the window is dragged. |

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `TsgcUIFrameCaptionAlignment CaptionAlignment { get; set; }` | [TsgcUIFrameCaptionAlignment](../types/TsgcUIFrameCaptionAlignment.md) | fcaCenter (default for the ribbon form) centres the caption on the window and places the QAT between the icon and the caption. fcaLeft places the caption after the icon and the QAT after the caption. |
| `bool Enabled { get; set; }` | `bool` | Applies the themed frame. Default True. False restores the native frame and the QAT row of the ribbon. |
| `Form Form { get; set; }` | `Form` | The owner form (public, read-only). |
| `bool Hooked { get; }` | `bool` | |
| `TsgcUIFormFrameModel Model { get; }` | [TsgcUIFormFrameModel](../types/TsgcUIFormFrameModel.md) | The framework neutral model of the title bar: layout, hit test and button states (public, read-only). |
| `bool QATInTitleBar { get; }` | `bool` | True while the QAT of the ribbon is shown in the title bar (public, read-only). |
| `TsgcWinFormsRibbon Ribbon { get; set; }` | `TsgcWinFormsRibbon` | The ribbon of the form. Its QAT goes in the title bar and its theme colours the title bar. Cleared when the ribbon is freed. |
| `bool ShowCaption { get; set; }` | `bool` | Shows the caption of the form. Default True. |
| `bool ShowIcon { get; set; }` | `bool` | Shows the window icon at the left. Default True. |
| `ISite Site { get; set; }` | `ISite` | |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](../types/TsgcUITheme.md) | Theme of the title bar, utDefault follows the application theme. While Ribbon is assigned, the title bar follows the theme of the ribbon. |
| `TsgcWinFormsFormTitleBar TitleBar { get; }` | [TsgcWinFormsFormTitleBar](../types/TsgcWinFormsFormTitleBar.md) | The title bar control, nil while the frame is not applied (public, read-only). |
| `int TitleBarHeight { get; set; }` | `int` | Height of the title bar in logical pixels, multiplied by the scale of the monitor. Default 32. |
| `TsgcWinFormsRibbonTitleBarQAT TitleBarQAT { get; }` | `TsgcWinFormsRibbonTitleBarQAT` | The QAT control of the title bar, nil before the frame is applied (public, read-only). |

## Events

| Event | Handler | Description |
| --- | --- | --- |
| `HitTest` | `EventHandler<TsgcWinFormsFormFrameHitTestEventArgs>` | |
| `PaintTitleBar` | `EventHandler<TsgcWinFormsFormFramePaintEventArgs>` | |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `bool ExecuteButton(TsgcUIFrameButton aButton)` | `bool` | |
| `TsgcUIFrameHit HitTestAt(Point aScreen)` | [TsgcUIFrameHit](../types/TsgcUIFrameHit.md) | |
| `void ShowSystemMenu(Point aScreen)` | `void` | |

