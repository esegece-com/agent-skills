# TsgcFMXNavigationTabbedForm

unit: sgcNavigation_TabbedForm_FMX

Add `sgcNavigation_TabbedForm_FMX` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcNavigation_TabbedForm_FMX

**TsgcFMXNavigationTabbedForm** is the FireMonkey tabbed form, from Delphi XE6 on. It moves a TsgcFMXNavigationTabs of the form into a themed title bar, between the window icon and the caption buttons, with the properties, methods and events of TsgcVCLNavigationTabbedForm. The title bar is an FMX control aligned MostTop, so it stays above the Top aligned controls of the form.

The themed frame is applied on Windows only, Vista and later with DWM composition. On macOS, Linux, iOS and Android the native title bar stays and the strip stays where it was placed on the form, so the same form runs on every platform. Without DWM composition, at design time and with Enabled False the native frame is kept too. See Window frame.

### Differences from the VCL tabbed form

| Member | Description |
| --- | --- |
| TearOffMode | The values are fttmNone, fttmEvent (default) and fttmNewForm, with the same meaning as ttmNone, ttmEvent and ttmNewForm. Tear-off works on Windows only, Registered edition. |
| OnCreateTearOffForm(Sender, aIndex, var aForm: TCommonCustomForm) | The form is a TCommonCustomForm that has its own TsgcFMXNavigationTabbedForm with Tabs. |
| FrameAt, InsertIndexAt, DockAt | Windows only. The screen points are device pixels, as GetCursorPos returns them. |
| MoveTab, FrameOfForm | Every platform. A moved tab keeps its caption, image index, hint, state, colour, tag and name. |
| OnHitTest(Sender, aX, aY: Single, var aHit) | The point is in title bar local coordinates, as Single values. |
| Window handle | FireMonkey recreates the window of a form in some cases, such as a change of the border style. The frame hooks the new window when it is created (Delphi 10.1 Berlin and later) or the next time the title bar paints. |

### Example

```pascal
unit uBrowserFMX;

interface

uses
  System.Classes, System.UITypes, FMX.Types, FMX.Controls, FMX.Forms,
  FMX.Layouts,
  sgcNavigation_Tabs, sgcNavigation_Tabs_FMX, sgcNavigation_TabbedForm_FMX;

type
  TfrmBrowser = class(TForm)
  private
    FTabs: TsgcFMXNavigationTabs;
    FFrame: TsgcFMXNavigationTabbedForm;
    FTornOff: Boolean;
    procedure OnFrameCreateTearOffForm(Sender: TObject; aIndex: Integer;
      var aForm: TCommonCustomForm);
    procedure OnBrowserClose(Sender: TObject; var Action: TCloseAction);
  public
    constructor Create(aOwner: TComponent); override;
    constructor CreateBrowser(aOwner: TComponent; aTornOff: Boolean);
  end;

implementation

constructor TfrmBrowser.Create(aOwner: TComponent);
begin
  CreateBrowser(aOwner, False);
end;

constructor TfrmBrowser.CreateBrowser(aOwner: TComponent; aTornOff: Boolean);
var
  oPage: TLayout;
begin
  inherited CreateNew(aOwner);
  Caption := 'Browser';
  FTornOff := aTornOff;
  OnClose := OnBrowserClose;

  FTabs := TsgcFMXNavigationTabs.Create(Self);
  FTabs.Parent := Self;
  if not aTornOff then
  begin
    oPage := TLayout.Create(Self);
    oPage.Parent := Self;
    oPage.Align := TAlignLayout.Client;
    FTabs.Tabs.AddTab('Start').Control := oPage;
    FTabs.ActiveIndex := 0;
  end;

  // Windows: the strip moves into the title bar; on the other platforms
  // the native title bar stays and the strip stays at the top of the form
  FFrame := TsgcFMXNavigationTabbedForm.Create(Self);
  FFrame.Tabs := FTabs;
  FFrame.TearOffMode := fttmNewForm;
  FFrame.OnCreateTearOffForm := OnFrameCreateTearOffForm;
end;

procedure TfrmBrowser.OnFrameCreateTearOffForm(Sender: TObject;
  aIndex: Integer; var aForm: TCommonCustomForm);
begin
  aForm := TfrmBrowser.CreateBrowser(Application, True);
end;

procedure TfrmBrowser.OnBrowserClose(Sender: TObject;
  var Action: TCloseAction);
begin
  if FTornOff then
    Action := TCloseAction.caFree;
end;

end.
```

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `Tabs: TsgcFMXNavigationTabs` | [TsgcFMXNavigationTabs](../types/TsgcFMXNavigationTabs.md) | `__property TsgcFMXNavigationTabs * Tabs;` |
| `Notebook: TsgcFMXNavigationNotebook` | [TsgcFMXNavigationNotebook](../types/TsgcFMXNavigationNotebook.md) | `__property TsgcFMXNavigationNotebook * Notebook;` |
| `TearOffMode: TsgcFMXNavigationTabTearOffMode` | [TsgcFMXNavigationTabTearOffMode](../types/TsgcFMXNavigationTabTearOffMode.md) | `__property TsgcFMXNavigationTabTearOffMode TearOffMode;` |
| `ShowCaption: Boolean` | `Boolean` | `__property bool ShowCaption;` |
| `Applied: Boolean (read-only)` | `Boolean` | `__property bool Applied /* read-only */;` |
| `Form: TCommonCustomForm (read-only)` | `TCommonCustomForm` | `__property TCommonCustomForm * Form /* read-only */;` |
| `Model: TsgcUIFormFrameModel (read-only)` | [TsgcUIFormFrameModel](../types/TsgcUIFormFrameModel.md) | `__property TsgcUIFormFrameModel * Model /* read-only */;` |
| `TitleBar: TsgcUIFMXFormTitleBar (read-only)` | [TsgcUIFMXFormTitleBar](../types/TsgcUIFMXFormTitleBar.md) | `__property TsgcUIFMXFormTitleBar * TitleBar /* read-only */;` |
| `Enabled: Boolean` | `Boolean` | `__property bool Enabled;` |
| `TitleBarHeight: Integer` | `Integer` | `__property int TitleBarHeight;` |
| `ShowIcon: Boolean` | `Boolean` | `__property bool ShowIcon;` |
| `CaptionAlignment: TsgcUIFrameCaptionAlignment` | [TsgcUIFrameCaptionAlignment](../types/TsgcUIFrameCaptionAlignment.md) | `__property TsgcUIFrameCaptionAlignment CaptionAlignment;` |
| `Theme: TsgcUITheme` | [TsgcUITheme](../types/TsgcUITheme.md) | `__property TsgcUITheme Theme;` |

## Events

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `OnCreateTearOffForm: TsgcFMXNavigationTearOffFormEvent` | [TsgcFMXNavigationTearOffFormEvent](../types/TsgcFMXNavigationTearOffFormEvent.md) | `__property TsgcFMXNavigationTearOffFormEvent OnCreateTearOffForm;` |
| `OnHitTest: TsgcUIFMXFormFrameHitEvent` | [TsgcUIFMXFormFrameHitEvent](../types/TsgcUIFMXFormFrameHitEvent.md) | `__property TsgcUIFMXFormFrameHitEvent OnHitTest;` |
| `OnPaintTitleBar: TsgcUIFMXFormFramePaintEvent` | [TsgcUIFMXFormFramePaintEvent](../types/TsgcUIFMXFormFramePaintEvent.md) | `__property TsgcUIFMXFormFramePaintEvent OnPaintTitleBar;` |

## Methods

Delphi

```pascal
class function FrameOfForm(aForm: TCommonCustomForm): TsgcFMXNavigationTabbedForm;
class function FrameAt(const aScreenPoint: TPoint; aExclude: TsgcFMXNavigationTabbedForm = nil): TsgcFMXNavigationTabbedForm;
function InsertIndexAt(const aScreenPoint: TPoint): Integer;
function DockAt(const aScreenPoint: TPoint): Boolean;
function MoveTab(aIndex: Integer; aTarget: TsgcFMXNavigationTabbedForm; aInsertIndex: Integer = -1): Boolean;
procedure UpdateFrame;
function FormWnd: HWND;
function Hooked: Boolean;
function ScreenToDevice(const aPoint: TPointF): TPoint;
function DeviceToTitleBar(const aPoint: TPoint): TPointF;
function TitleBarToDevice(aX, aY: Single): TPoint;
```

C++Builder

```cpp
static TsgcFMXNavigationTabbedForm * __fastcall FrameOfForm(TCommonCustomForm * aForm);
static TsgcFMXNavigationTabbedForm * __fastcall FrameAt(const TPoint &aScreenPoint, TsgcFMXNavigationTabbedForm * aExclude = nil);
int __fastcall InsertIndexAt(const TPoint &aScreenPoint);
bool __fastcall DockAt(const TPoint &aScreenPoint);
bool __fastcall MoveTab(int aIndex, TsgcFMXNavigationTabbedForm * aTarget, int aInsertIndex = -1);
void __fastcall UpdateFrame();
HWND __fastcall FormWnd();
bool __fastcall Hooked();
TPoint __fastcall ScreenToDevice(const TPointF &aPoint);
TPointF __fastcall DeviceToTitleBar(const TPoint &aPoint);
TPoint __fastcall TitleBarToDevice(float aX, float aY);
```

