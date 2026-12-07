# TsgcVCLNavigationTabbedForm

unit: sgcNavigation_TabbedForm_VCL

Add `sgcNavigation_TabbedForm_VCL` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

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

```pascal
unit uBrowser;

interface

uses
  SysUtils, Classes, Controls, Forms, ExtCtrls,
  sgcNavigation_Tabs, sgcNavigation_Tabs_VCL, sgcNavigation_TabbedForm_VCL;

type
  TfrmBrowser = class(TForm)
  private
    FTabs: TsgcVCLNavigationTabs;
    FFrame: TsgcVCLNavigationTabbedForm;
    FTornOff: Boolean;
    procedure DoSetup;
    procedure OnTabsNewTab(Sender: TObject);
    procedure OnFrameCreateTearOffForm(Sender: TObject; aIndex: Integer;
      var aForm: TCustomForm);
    procedure OnBrowserClose(Sender: TObject; var Action: TCloseAction);
  public
    // the main window, with a first tab
    constructor Create(aOwner: TComponent); override;
    // an empty window that receives a torn off tab
    constructor CreateTornOff(aOwner: TComponent);
  end;

implementation

constructor TfrmBrowser.Create(aOwner: TComponent);
begin
  inherited CreateNew(aOwner);
  DoSetup;
  OnTabsNewTab(nil);
end;

constructor TfrmBrowser.CreateTornOff(aOwner: TComponent);
begin
  inherited CreateNew(aOwner);
  FTornOff := True;
  DoSetup;
end;

procedure TfrmBrowser.DoSetup;
begin
  Caption := 'Browser';
  Width := 900;
  Height := 600;
  OnClose := OnBrowserClose;

  // the tab strip of the form
  FTabs := TsgcVCLNavigationTabs.Create(Self);
  FTabs.Parent := Self;
  FTabs.OnNewTab := OnTabsNewTab;

  // the frame moves the strip into the title bar
  FFrame := TsgcVCLNavigationTabbedForm.Create(Self);
  FFrame.Tabs := FTabs;
  FFrame.TearOffMode := ttmNewForm;
  FFrame.OnCreateTearOffForm := OnFrameCreateTearOffForm;
end;

procedure TfrmBrowser.OnTabsNewTab(Sender: TObject);
var
  oPage: TPanel;
  oTab: TsgcNavigationTab;
begin
  oPage := TPanel.Create(Self);
  oPage.Parent := Self;
  oPage.Align := alClient;
  oPage.Caption := 'Page ' + IntToStr(FTabs.Tabs.Count + 1);

  oTab := FTabs.Tabs.AddTab(oPage.Caption);
  oTab.Control := oPage;
  FTabs.ActiveIndex := FTabs.Tabs.Count - 1;
end;

procedure TfrmBrowser.OnFrameCreateTearOffForm(Sender: TObject;
  aIndex: Integer; var aForm: TCustomForm);
begin
  // the frame moves the tab to this form and shows it under the pointer
  aForm := TfrmBrowser.CreateTornOff(Application);
end;

procedure TfrmBrowser.OnBrowserClose(Sender: TObject;
  var Action: TCloseAction);
begin
  // a torn off window is closed when its tabs are dropped on another one
  if FTornOff then
    Action := caFree;
end;

end.
```

C++Builder: The same form in C++Builder:

```cpp
#include <vcl.h>
#include "sgcNavigation_Tabs.hpp"
#include "sgcNavigation_Tabs_VCL.hpp"
#include "sgcNavigation_TabbedForm_VCL.hpp"

class TBrowserForm : public TForm
{
private:
  TsgcVCLNavigationTabs *FTabs;
  TsgcVCLNavigationTabbedForm *FFrame;
  bool FTornOff;
  void __fastcall OnTabsNewTab(TObject *Sender);
  void __fastcall OnFrameCreateTearOffForm(TObject *Sender, int aIndex,
    TCustomForm *&aForm);
  void __fastcall OnBrowserClose(TObject *Sender, TCloseAction &Action);
  void __fastcall DoSetup();
public:
  // the main window, with a first tab
  __fastcall TBrowserForm(TComponent *AOwner);
  // an empty window that receives a torn off tab
  __fastcall TBrowserForm(TComponent *AOwner, bool aTornOff);
};

__fastcall TBrowserForm::TBrowserForm(TComponent *AOwner)
  : TForm(AOwner, 0), FTornOff(false)
{
  DoSetup();
  OnTabsNewTab(NULL);
}

__fastcall TBrowserForm::TBrowserForm(TComponent *AOwner, bool aTornOff)
  : TForm(AOwner, 0), FTornOff(aTornOff)
{
  DoSetup();
}

void __fastcall TBrowserForm::DoSetup()
{
  Caption = L"Browser";
  Width = 900;
  Height = 600;
  OnClose = OnBrowserClose;

  // the tab strip of the form
  FTabs = new TsgcVCLNavigationTabs(this);
  FTabs->Parent = this;
  FTabs->OnNewTab = OnTabsNewTab;

  // the frame moves the strip into the title bar
  FFrame = new TsgcVCLNavigationTabbedForm(this);
  FFrame->Tabs = FTabs;
  FFrame->TearOffMode = ttmNewForm;
  FFrame->OnCreateTearOffForm = OnFrameCreateTearOffForm;
}

void __fastcall TBrowserForm::OnTabsNewTab(TObject *Sender)
{
  TPanel *oPage = new TPanel(this);
  oPage->Parent = this;
  oPage->Align = alClient;
  oPage->Caption = L"Page " + IntToStr(FTabs->Tabs->Count + 1);

  TsgcNavigationTab *oTab = FTabs->Tabs->AddTab(oPage->Caption);
  oTab->Control = oPage;
  FTabs->ActiveIndex = FTabs->Tabs->Count - 1;
}

void __fastcall TBrowserForm::OnFrameCreateTearOffForm(TObject *Sender,
  int aIndex, TCustomForm *&aForm)
{
  // the frame moves the tab to this form and shows it under the pointer
  aForm = new TBrowserForm(Application, true);
}

void __fastcall TBrowserForm::OnBrowserClose(TObject *Sender,
  TCloseAction &Action)
{
  // a torn off window is closed when its tabs are dropped on another one
  if (FTornOff)
    Action = caFree;
}
```

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `Tabs: TsgcVCLNavigationTabs` | [TsgcVCLNavigationTabs](../types/TsgcVCLNavigationTabs.md) | `__property TsgcVCLNavigationTabs * Tabs;` | The TsgcVCLNavigationTabs of the form that moves into the title bar. |
| `Notebook: TsgcVCLNavigationNotebook` | [TsgcVCLNavigationNotebook](../types/TsgcVCLNavigationNotebook.md) | `__property TsgcVCLNavigationNotebook * Notebook;` | Used when Tabs is nil: the TsgcVCLNavigationNotebook whose strip moves into the title bar. |
| `TearOffMode: TsgcNavigationTabTearOffMode` | [TsgcNavigationTabTearOffMode](../types/TsgcNavigationTabTearOffMode.md) | `__property TsgcNavigationTabTearOffMode TearOffMode;` | What a tab dragged off the strip does, see Tear-off below. ttmNone, ttmEvent (default) or ttmNewForm. Registered edition. |
| `ShowCaption: Boolean` | `Boolean` | `__property bool ShowCaption;` | Paints the caption of the form, default False for the tabbed form. |
| `Applied: Boolean (read-only)` | `Boolean` | `__property bool Applied /* read-only */;` | Public, read only. True while the themed frame replaces the native caption. |
| `Form: TCustomForm (read-only)` | `TCustomForm` | `__property TCustomForm * Form /* read-only */;` | Public. The owner form, the framework neutral title bar model (TsgcUIFormFrameModel) and the title bar control, nil while the frame is not applied. |
| `Model: TsgcUIFormFrameModel (read-only)` | [TsgcUIFormFrameModel](../types/TsgcUIFormFrameModel.md) | `__property TsgcUIFormFrameModel * Model /* read-only */;` | Public. The owner form, the framework neutral title bar model (TsgcUIFormFrameModel) and the title bar control, nil while the frame is not applied. |
| `TitleBar: TsgcUIVCLFormTitleBar (read-only)` | [TsgcUIVCLFormTitleBar](../types/TsgcUIVCLFormTitleBar.md) | `__property TsgcUIVCLFormTitleBar * TitleBar /* read-only */;` | Public. The owner form, the framework neutral title bar model (TsgcUIFormFrameModel) and the title bar control, nil while the frame is not applied. |
| `Enabled: Boolean` | `Boolean` | `__property bool Enabled;` | Applies the themed frame, default True. False keeps the native frame. |
| `TitleBarHeight: Integer` | `Integer` | `__property int TitleBarHeight;` | The height of the title bar in logical pixels, 40 by default for the tabbed form. |
| `ShowIcon: Boolean` | `Boolean` | `__property bool ShowIcon;` | Paints the window icon at the left of the title bar, default True. A click on the icon shows the system menu. |
| `CaptionAlignment: TsgcUIFrameCaptionAlignment` | [TsgcUIFrameCaptionAlignment](../types/TsgcUIFrameCaptionAlignment.md) | `__property TsgcUIFrameCaptionAlignment CaptionAlignment;` | fcaLeft (default) or fcaCenter. |
| `Theme: TsgcUITheme` | [TsgcUITheme](../types/TsgcUITheme.md) | `__property TsgcUITheme Theme;` | The theme of the title bar. utDefault (default) follows the application theme, see Themes. |

## Events

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `OnCreateTearOffForm: TsgcVCLNavigationTearOffFormEvent` | [TsgcVCLNavigationTearOffFormEvent](../types/TsgcVCLNavigationTearOffFormEvent.md) | `__property TsgcVCLNavigationTearOffFormEvent OnCreateTearOffForm;` | TearOffMode ttmNewForm: a tab was torn off away from any tabbed form. Create a form that has its own TsgcVCLNavigationTabbedForm with Tabs and return it in aForm, and the tab moves to it. nil keeps the tab where it is. Registered edition. |
| `OnHitTest: TsgcUIVCLFormFrameHitEvent` | [TsgcUIVCLFormFrameHitEvent](../types/TsgcUIVCLFormFrameHitEvent.md) | `__property TsgcUIVCLFormFrameHitEvent OnHitTest;` | Changes what a point of the title bar is (title bar client pixels): fhClient, fhCaption, fhMinimize, fhMaximize, fhClose, fhSysMenu, fhTop, fhTopLeft or fhTopRight. |
| `OnPaintTitleBar: TsgcUIVCLFormFramePaintEvent` | [TsgcUIVCLFormFramePaintEvent](../types/TsgcUIVCLFormFramePaintEvent.md) | `__property TsgcUIVCLFormFramePaintEvent OnPaintTitleBar;` | Custom drawing on the sgcUICore canvas after the default title bar. aRect is in device pixels and aScale is the DPI scale. |

## Methods

Delphi

```pascal
class function FrameOfForm(aForm: TCustomForm): TsgcVCLNavigationTabbedForm;
class function FrameAt(const aScreenPoint: TPoint; aExclude: TsgcVCLNavigationTabbedForm = nil): TsgcVCLNavigationTabbedForm;
function InsertIndexAt(const aScreenPoint: TPoint): Integer;
function MoveTab(aIndex: Integer; aTarget: TsgcVCLNavigationTabbedForm; aInsertIndex: Integer = -1): Boolean;
function DockAt(const aScreenPoint: TPoint): Boolean;
procedure UpdateFrame;
```

C++Builder

```cpp
static TsgcVCLNavigationTabbedForm * __fastcall FrameOfForm(TCustomForm * aForm);
static TsgcVCLNavigationTabbedForm * __fastcall FrameAt(const TPoint &aScreenPoint, TsgcVCLNavigationTabbedForm * aExclude = nil);
int __fastcall InsertIndexAt(const TPoint &aScreenPoint);
bool __fastcall MoveTab(int aIndex, TsgcVCLNavigationTabbedForm * aTarget, int aInsertIndex = -1);
bool __fastcall DockAt(const TPoint &aScreenPoint);
void __fastcall UpdateFrame();
```

| Methods | Description |
| --- | --- |
| `FrameOfForm` | Class function. The tabbed form of a form, nil when none. |
| `FrameAt` | Class function. The applied tabbed form with Tabs whose title bar is under a screen point, the topmost window other than aExclude, nil when none. |
| `InsertIndexAt` | The index a tab dropped at a screen point gets in Tabs. |
| `MoveTab` | Moves the tab aIndex of Tabs to the Tabs of another tabbed form at aInsertIndex (-1 adds it at the end) and activates it there. The tab keeps its caption, glyph, image index, hint, state, colour, tag and name. Its Control is parented where the pages of the target are, or on the target form, and when the source form owned it, the control and its children become owned by the target form. Event handlers of the page keep pointing at the source form. True when the tab was moved. |
| `DockAt` | Moves every tab to the tabbed form whose title bar is under a screen point and closes this form when no tab is left. True when the tabs were moved. |
| `UpdateFrame` | Applies or removes the frame again, for example after a change of the DWM composition. |

## Method details

### FrameOfForm

Class function. The tabbed form of a form, nil when none.

```pascal
class function FrameOfForm(aForm: TCustomForm): TsgcVCLNavigationTabbedForm;
```

```cpp
static TsgcVCLNavigationTabbedForm * __fastcall FrameOfForm(TCustomForm * aForm);
```

### FrameAt

Class function. The applied tabbed form with Tabs whose title bar is under a screen point, the topmost window other than aExclude, nil when none.

```pascal
class function FrameAt(const aScreenPoint: TPoint; aExclude: TsgcVCLNavigationTabbedForm = nil): TsgcVCLNavigationTabbedForm;
```

```cpp
static TsgcVCLNavigationTabbedForm * __fastcall FrameAt(const TPoint &aScreenPoint, TsgcVCLNavigationTabbedForm * aExclude = nil);
```

### InsertIndexAt

The index a tab dropped at a screen point gets in Tabs.

```pascal
function InsertIndexAt(const aScreenPoint: TPoint): Integer;
```

```cpp
int __fastcall InsertIndexAt(const TPoint &aScreenPoint);
```

### MoveTab

Moves the tab aIndex of Tabs to the Tabs of another tabbed form at aInsertIndex (-1 adds it at the end) and activates it there. The tab keeps its caption, glyph, image index, hint, state, colour, tag and name. Its Control is parented where the pages of the target are, or on the target form, and when the source form owned it, the control and its children become owned by the target form. Event handlers of the page keep pointing at the source form. True when the tab was moved.

```pascal
function MoveTab(aIndex: Integer; aTarget: TsgcVCLNavigationTabbedForm; aInsertIndex: Integer = -1): Boolean;
```

```cpp
bool __fastcall MoveTab(int aIndex, TsgcVCLNavigationTabbedForm * aTarget, int aInsertIndex = -1);
```

### DockAt

Moves every tab to the tabbed form whose title bar is under a screen point and closes this form when no tab is left. True when the tabs were moved.

```pascal
function DockAt(const aScreenPoint: TPoint): Boolean;
```

```cpp
bool __fastcall DockAt(const TPoint &aScreenPoint);
```

### UpdateFrame

Applies or removes the frame again, for example after a change of the DWM composition.

```pascal
procedure UpdateFrame;
```

```cpp
void __fastcall UpdateFrame();
```

