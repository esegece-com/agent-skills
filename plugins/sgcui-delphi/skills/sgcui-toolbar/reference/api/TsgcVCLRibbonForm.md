# TsgcVCLRibbonForm

unit: sgcToolbar_RibbonForm_VCL

Add `sgcToolbar_RibbonForm_VCL` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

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

### Example

A ribbon with a Save and an Undo command in the QAT, and the ribbon form that moves the QAT and the caption into the title bar.

```pascal
uses
  Classes, SysUtils, Controls, Forms,
  sgcUICore_FormFrame, sgcToolbar_Ribbon_Model, sgcToolbar_Ribbon_VCL,
  sgcToolbar_RibbonForm_VCL;

procedure TMainForm.FormCreate(Sender: TObject);
var
  oTab: TsgcRibbonTab;
  oGroup: TsgcRibbonGroup;
  oItem: TsgcRibbonItem;
begin
  Caption := 'Document1';
  // the ribbon, aligned to the top
  Ribbon := TsgcVCLRibbon.Create(Self);
  Ribbon.Parent := Self;
  Ribbon.Model.BeginUpdate;
  try
    oTab := Ribbon.Tabs.Add;
    oTab.Caption := 'Home';
    oGroup := oTab.Groups.Add;
    oGroup.Caption := 'File';
    oItem := oGroup.Items.Add;
    oItem.Name := 'Save';            // the QAT refers to the items by Name
    oItem.Caption := 'Save';
    oItem := oGroup.Items.Add;
    oItem.Name := 'Undo';
    oItem.Caption := 'Undo';
    oItem.Size := risSmall;
    // the Quick Access Toolbar
    Ribbon.QuickAccess.Add.ItemName := 'Save';
    Ribbon.QuickAccess.Add.ItemName := 'Undo';
  finally
    Ribbon.Model.EndUpdate;
  end;
  Ribbon.OnItemClick := RibbonItemClick;
  // the window frame: the QAT and the centred caption go in the title bar
  RibbonForm := TsgcVCLRibbonForm.Create(Self);   // the owner is the form
  RibbonForm.Ribbon := Ribbon;
end;

procedure TMainForm.RibbonItemClick(Sender: TObject; aItem: TsgcRibbonItem);
begin
  if RibbonForm.QATInTitleBar then
    Caption := aItem.Name + ' (QAT in the title bar)'
  else
    Caption := aItem.Name;
end;
```

```cpp
#include <vcl.h>
#include "sgcToolbar_Ribbon_Model.hpp"
#include "sgcToolbar_Ribbon_VCL.hpp"
#include "sgcToolbar_RibbonForm_VCL.hpp"

void __fastcall CreateRibbon(TForm *Form)
{
  // the ribbon, aligned to the top
  TsgcVCLRibbon *Ribbon = new TsgcVCLRibbon(Form);
  Ribbon->Parent = Form;
  TsgcRibbonTab *Tab = Ribbon->Tabs->Add();
  Tab->Caption = "Home";
  TsgcRibbonGroup *Group = Tab->Groups->Add();
  Group->Caption = "File";
  TsgcRibbonItem *Item = Group->Items->Add();
  Item->Name = "Save";
  Item->Caption = "Save";
  Ribbon->QuickAccess->Add()->ItemName = "Save";

  // the window frame: the QAT and the centred caption in the title bar
  TsgcVCLRibbonForm *RibbonForm = new TsgcVCLRibbonForm(Form);
  RibbonForm->Ribbon = Ribbon;
}
```

At design time drop a TsgcVCLRibbon and a TsgcVCLRibbonForm on the form and pick the ribbon in the Ribbon property. The IDE shows the native frame, the themed title bar appears when the application runs.

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `TitleBarQAT: TsgcVCLRibbonTitleBarQAT (read-only)` | [TsgcVCLRibbonTitleBarQAT](../types/TsgcVCLRibbonTitleBarQAT.md) | `__property TsgcVCLRibbonTitleBarQAT * TitleBarQAT /* read-only */;` | The QAT control of the title bar, nil before the frame is applied (public, read-only). |
| `QATInTitleBar: Boolean (read-only)` | `Boolean` | `__property bool QATInTitleBar /* read-only */;` | True while the QAT of the ribbon is shown in the title bar (public, read-only). |
| `Ribbon: TsgcVCLRibbon` | [TsgcVCLRibbon](../types/TsgcVCLRibbon.md) | `__property TsgcVCLRibbon * Ribbon;` | The ribbon of the form. Its QAT goes in the title bar and its theme colours the title bar. Cleared when the ribbon is freed. |
| `CaptionAlignment: TsgcUIFrameCaptionAlignment` | [TsgcUIFrameCaptionAlignment](../types/TsgcUIFrameCaptionAlignment.md) | `__property TsgcUIFrameCaptionAlignment CaptionAlignment;` | fcaCenter (default for the ribbon form) centres the caption on the window and places the QAT between the icon and the caption. fcaLeft places the caption after the icon and the QAT after the caption. |
| `Applied: Boolean (read-only)` | `Boolean` | `__property bool Applied /* read-only */;` | True while the themed frame replaces the native caption (public, read-only). |
| `Form: TCustomForm (read-only)` | `TCustomForm` | `__property TCustomForm * Form /* read-only */;` | The owner form (public, read-only). |
| `Model: TsgcUIFormFrameModel (read-only)` | [TsgcUIFormFrameModel](../types/TsgcUIFormFrameModel.md) | `__property TsgcUIFormFrameModel * Model /* read-only */;` | The framework neutral model of the title bar: layout, hit test and button states (public, read-only). |
| `TitleBar: TsgcUIVCLFormTitleBar (read-only)` | [TsgcUIVCLFormTitleBar](../types/TsgcUIVCLFormTitleBar.md) | `__property TsgcUIVCLFormTitleBar * TitleBar /* read-only */;` | The title bar control, nil while the frame is not applied (public, read-only). |
| `Enabled: Boolean` | `Boolean` | `__property bool Enabled;` | Applies the themed frame. Default True. False restores the native frame and the QAT row of the ribbon. |
| `TitleBarHeight: Integer` | `Integer` | `__property int TitleBarHeight;` | Height of the title bar in logical pixels, multiplied by the scale of the monitor. Default 32. |
| `ShowIcon: Boolean` | `Boolean` | `__property bool ShowIcon;` | Shows the window icon at the left. Default True. |
| `ShowCaption: Boolean` | `Boolean` | `__property bool ShowCaption;` | Shows the caption of the form. Default True. |
| `Theme: TsgcUITheme` | [TsgcUITheme](../types/TsgcUITheme.md) | `__property TsgcUITheme Theme;` | Theme of the title bar, utDefault follows the application theme. While Ribbon is assigned, the title bar follows the theme of the ribbon. |

## Events

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `OnHitTest: TsgcUIVCLFormFrameHitEvent` | [TsgcUIVCLFormFrameHitEvent](../types/TsgcUIVCLFormFrameHitEvent.md) | `__property TsgcUIVCLFormFrameHitEvent OnHitTest;` | Fired for every hit test of the title bar, aX and aY in title bar client pixels. Change aHit (fhClient, fhCaption, fhMinimize, fhMaximize, fhClose, fhSysMenu, fhTop, fhTopLeft or fhTopRight) to change what the point does. |
| `OnPaintTitleBar: TsgcUIVCLFormFramePaintEvent` | [TsgcUIVCLFormFramePaintEvent](../types/TsgcUIVCLFormFramePaintEvent.md) | `__property TsgcUIVCLFormFramePaintEvent OnPaintTitleBar;` | Fired after the default title bar is painted, to draw on top of it. aRect is in device pixels. |

## Methods

Delphi

```pascal
procedure UpdateFrame;
```

C++Builder

```cpp
void __fastcall UpdateFrame();
```

| Methods | Description |
| --- | --- |
| `UpdateFrame` | Applies or removes the frame again, for example after a change of the DWM composition. |

## Method details

### UpdateFrame

Applies or removes the frame again, for example after a change of the DWM composition.

```pascal
procedure UpdateFrame;
```

```cpp
void __fastcall UpdateFrame();
```

