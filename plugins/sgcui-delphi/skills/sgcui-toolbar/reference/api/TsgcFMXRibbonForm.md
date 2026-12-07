# TsgcFMXRibbonForm

unit: sgcToolbar_RibbonForm_FMX

Add `sgcToolbar_RibbonForm_FMX` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcToolbar_RibbonForm_FMX

**TsgcFMXRibbonForm** is the FireMonkey twin of TsgcVCLRibbonForm: the Office style window frame of a form with a TsgcFMXRibbon. On Windows it replaces the native caption of its owner form with a themed title bar that shows the window icon, the Quick Access Toolbar of the ribbon, the caption centred on the window and the caption buttons. The ribbon stays aligned to the top right below the title bar, and the title bar takes the colour of the tab row of the ribbon theme. Drop it on the form and assign the ribbon to **Ribbon**.

The ribbon form is not part of the Community edition (SGC_TOOLBAR_ADVANCED), like the ribbon, and needs FireMonkey (XE6 and later). See Editions.

### The window frame

TsgcFMXRibbonForm descends from **TsgcUIFMXFormFrame** (unit sgcUICore_FormFrame_FMX), the themed window frame of sgcUICore for FireMonkey. On Windows the frame subclasses the window of the form and handles the non client messages like the VCL frame: the native caption is removed, the native resize borders, the shadow, the system menu and the Windows 11 snap layouts stay. The title bar (TsgcUIFMXFormTitleBar) is an FMX control aligned MostTop, so it stays above the controls aligned to the top, the ribbon included. FireMonkey recreates the window of a form in some cases, such as a change of the border style: the frame hooks the new window when it is created (Delphi 10.1 and later) or when the title bar paints next.

On macOS, Linux, iOS and Android, without DWM composition, at design time or with **Enabled** False the frame does nothing: the native title bar stays and the ribbon shows its own QAT row.

### Quick Access Toolbar in the title bar

When the frame is applied, the ribbon form creates a **TsgcFMXRibbonTitleBarQAT** control in the title bar, between the window icon and the centred caption, and sets **QATHost** of the ribbon. The ribbon model lays the QAT out in the rectangle of the control and no longer reserves its own QAT row. The control paints the QAT with the ribbon renderer and passes the mouse to the ribbon controller, so the clicks, the actions, the hover, the hints, the customize menu and the KeyTips are the ones of the ribbon. The empty space of the control drags the window. With **QATPosition** rqpBelow or **ShowQAT** False the title bar shows only the caption.

### Example

```pascal
uses
  System.Classes, System.SysUtils, FMX.Forms, FMX.Types,
  sgcUICore_FormFrame, sgcToolbar_Ribbon_Model, sgcToolbar_Ribbon_FMX,
  sgcToolbar_RibbonForm_FMX;

procedure TMainForm.FormCreate(Sender: TObject);
var
  oTab: TsgcRibbonTab;
  oGroup: TsgcRibbonGroup;
  oItem: TsgcRibbonItem;
begin
  Caption := 'Document1';
  Ribbon := TsgcFMXRibbon.Create(Self);
  Ribbon.Parent := Self;
  Ribbon.Align := TAlignLayout.Top;
  oTab := Ribbon.Tabs.Add;
  oTab.Caption := 'Home';
  oGroup := oTab.Groups.Add;
  oGroup.Caption := 'File';
  oItem := oGroup.Items.Add;
  oItem.Name := 'Save';
  oItem.Caption := 'Save';
  Ribbon.QuickAccess.Add.ItemName := 'Save';
  // Windows: the QAT and the centred caption go in the title bar;
  // macOS, Linux, iOS and Android keep the native title bar
  RibbonForm := TsgcFMXRibbonForm.Create(Self);
  RibbonForm.Ribbon := Ribbon;
end;
```

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `TitleBarQAT: TsgcFMXRibbonTitleBarQAT (read-only)` | [TsgcFMXRibbonTitleBarQAT](../types/TsgcFMXRibbonTitleBarQAT.md) | `__property TsgcFMXRibbonTitleBarQAT * TitleBarQAT /* read-only */;` | The QAT control of the title bar, nil before the frame is applied (public, read-only). |
| `QATInTitleBar: Boolean (read-only)` | `Boolean` | `__property bool QATInTitleBar /* read-only */;` | True while the QAT of the ribbon is shown in the title bar (public, read-only). |
| `Ribbon: TsgcFMXRibbon` | [TsgcFMXRibbon](../types/TsgcFMXRibbon.md) | `__property TsgcFMXRibbon * Ribbon;` | The ribbon of the form. Its QAT goes in the title bar and its theme colours the title bar. |
| `CaptionAlignment: TsgcUIFrameCaptionAlignment` | [TsgcUIFrameCaptionAlignment](../types/TsgcUIFrameCaptionAlignment.md) | `__property TsgcUIFrameCaptionAlignment CaptionAlignment;` | fcaCenter (default for the ribbon form) centres the caption on the window and places the QAT between the icon and the caption. fcaLeft places the caption after the icon and the QAT after the caption. |
| `Applied: Boolean (read-only)` | `Boolean` | `__property bool Applied /* read-only */;` | As in TsgcVCLRibbonForm (public, read-only). Form is a TCommonCustomForm. |
| `Form: TCommonCustomForm (read-only)` | `TCommonCustomForm` | `__property TCommonCustomForm * Form /* read-only */;` | As in TsgcVCLRibbonForm (public, read-only). Form is a TCommonCustomForm. |
| `Model: TsgcUIFormFrameModel (read-only)` | [TsgcUIFormFrameModel](../types/TsgcUIFormFrameModel.md) | `__property TsgcUIFormFrameModel * Model /* read-only */;` | As in TsgcVCLRibbonForm (public, read-only). Form is a TCommonCustomForm. |
| `TitleBar: TsgcUIFMXFormTitleBar (read-only)` | [TsgcUIFMXFormTitleBar](../types/TsgcUIFMXFormTitleBar.md) | `__property TsgcUIFMXFormTitleBar * TitleBar /* read-only */;` | As in TsgcVCLRibbonForm (public, read-only). Form is a TCommonCustomForm. |
| `Enabled: Boolean` | `Boolean` | `__property bool Enabled;` | Applies the themed frame. Default True. |
| `TitleBarHeight: Integer` | `Integer` | `__property int TitleBarHeight;` | Height of the title bar in FMX logical units. Default 32. |
| `ShowIcon: Boolean` | `Boolean` | `__property bool ShowIcon;` | Show the window icon and the caption. Default True. |
| `ShowCaption: Boolean` | `Boolean` | `__property bool ShowCaption;` | Show the window icon and the caption. Default True. |
| `Theme: TsgcUITheme` | [TsgcUITheme](../types/TsgcUITheme.md) | `__property TsgcUITheme Theme;` | Theme of the title bar, utDefault follows the application theme. While Ribbon is assigned, the title bar follows the theme of the ribbon. |

## Events

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `OnHitTest: TsgcUIFMXFormFrameHitEvent` | [TsgcUIFMXFormFrameHitEvent](../types/TsgcUIFMXFormFrameHitEvent.md) | `__property TsgcUIFMXFormFrameHitEvent OnHitTest;` | Fired for every hit test of the title bar, aX and aY in title bar client pixels. Change aHit (fhClient, fhCaption, fhMinimize, fhMaximize, fhClose, fhSysMenu, fhTop, fhTopLeft or fhTopRight) to change what the point does. |
| `OnPaintTitleBar: TsgcUIFMXFormFramePaintEvent` | [TsgcUIFMXFormFramePaintEvent](../types/TsgcUIFMXFormFramePaintEvent.md) | `__property TsgcUIFMXFormFramePaintEvent OnPaintTitleBar;` | Fired after the default title bar is painted, to draw on top of it. aRect is in device pixels. |

## Methods

Delphi

```pascal
procedure UpdateFrame;
function FormWnd: HWND;
function Hooked: Boolean;
function ScreenToDevice(const aPoint: TPointF): TPoint;
function DeviceToTitleBar(const aPoint: TPoint): TPointF;
function TitleBarToDevice(aX, aY: Single): TPoint;
```

C++Builder

```cpp
void __fastcall UpdateFrame();
HWND __fastcall FormWnd();
bool __fastcall Hooked();
TPoint __fastcall ScreenToDevice(const TPointF &aPoint);
TPointF __fastcall DeviceToTitleBar(const TPoint &aPoint);
TPoint __fastcall TitleBarToDevice(float aX, float aY);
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

