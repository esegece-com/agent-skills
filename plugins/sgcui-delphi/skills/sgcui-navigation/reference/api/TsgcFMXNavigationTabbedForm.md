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

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `Tabs: TsgcFMXNavigationTabs` | [TsgcFMXNavigationTabs](../types/TsgcFMXNavigationTabs.md) | `__property TsgcFMXNavigationTabs * Tabs;` | The TsgcVCLNavigationTabs of the form that moves into the title bar. |
| `Notebook: TsgcFMXNavigationNotebook` | [TsgcFMXNavigationNotebook](../types/TsgcFMXNavigationNotebook.md) | `__property TsgcFMXNavigationNotebook * Notebook;` | Used when Tabs is nil: the TsgcVCLNavigationNotebook whose strip moves into the title bar. |
| `TearOffMode: TsgcFMXNavigationTabTearOffMode` | [TsgcFMXNavigationTabTearOffMode](../types/TsgcFMXNavigationTabTearOffMode.md) | `__property TsgcFMXNavigationTabTearOffMode TearOffMode;` | The values are fttmNone, fttmEvent (default) and fttmNewForm, with the same meaning as ttmNone, ttmEvent and ttmNewForm. Tear-off works on Windows only, Registered edition. |
| `ShowCaption: Boolean` | `Boolean` | `__property bool ShowCaption;` | Paints the caption of the form, default False for the tabbed form. |
| `Applied: Boolean (read-only)` | `Boolean` | `__property bool Applied /* read-only */;` | Public, read only. True while the themed frame replaces the native caption. |
| `Form: TCommonCustomForm (read-only)` | `TCommonCustomForm` | `__property TCommonCustomForm * Form /* read-only */;` | Public. The owner form, the framework neutral title bar model (TsgcUIFormFrameModel) and the title bar control, nil while the frame is not applied. |
| `Model: TsgcUIFormFrameModel (read-only)` | [TsgcUIFormFrameModel](../types/TsgcUIFormFrameModel.md) | `__property TsgcUIFormFrameModel * Model /* read-only */;` | Public. The owner form, the framework neutral title bar model (TsgcUIFormFrameModel) and the title bar control, nil while the frame is not applied. |
| `TitleBar: TsgcUIFMXFormTitleBar (read-only)` | [TsgcUIFMXFormTitleBar](../types/TsgcUIFMXFormTitleBar.md) | `__property TsgcUIFMXFormTitleBar * TitleBar /* read-only */;` | Public. The owner form, the framework neutral title bar model (TsgcUIFormFrameModel) and the title bar control, nil while the frame is not applied. |
| `Enabled: Boolean` | `Boolean` | `__property bool Enabled;` | Applies the themed frame, default True. False keeps the native frame. |
| `TitleBarHeight: Integer` | `Integer` | `__property int TitleBarHeight;` | The height of the title bar in logical pixels, 40 by default for the tabbed form. |
| `ShowIcon: Boolean` | `Boolean` | `__property bool ShowIcon;` | Paints the window icon at the left of the title bar, default True. A click on the icon shows the system menu. |
| `CaptionAlignment: TsgcUIFrameCaptionAlignment` | [TsgcUIFrameCaptionAlignment](../types/TsgcUIFrameCaptionAlignment.md) | `__property TsgcUIFrameCaptionAlignment CaptionAlignment;` | fcaLeft (default) or fcaCenter. |
| `Theme: TsgcUITheme` | [TsgcUITheme](../types/TsgcUITheme.md) | `__property TsgcUITheme Theme;` | The theme of the title bar. utDefault (default) follows the application theme, see Themes. |

## Events

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `OnCreateTearOffForm: TsgcFMXNavigationTearOffFormEvent` | [TsgcFMXNavigationTearOffFormEvent](../types/TsgcFMXNavigationTearOffFormEvent.md) | `__property TsgcFMXNavigationTearOffFormEvent OnCreateTearOffForm;` | The form is a TCommonCustomForm that has its own TsgcFMXNavigationTabbedForm with Tabs. |
| `OnHitTest: TsgcUIFMXFormFrameHitEvent` | [TsgcUIFMXFormFrameHitEvent](../types/TsgcUIFMXFormFrameHitEvent.md) | `__property TsgcUIFMXFormFrameHitEvent OnHitTest;` | The point is in title bar local coordinates, as Single values. |
| `OnPaintTitleBar: TsgcUIFMXFormFramePaintEvent` | [TsgcUIFMXFormFramePaintEvent](../types/TsgcUIFMXFormFramePaintEvent.md) | `__property TsgcUIFMXFormFramePaintEvent OnPaintTitleBar;` | Custom drawing on the sgcUICore canvas after the default title bar. aRect is in device pixels and aScale is the DPI scale. |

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

| Methods | Description |
| --- | --- |
| `FrameOfForm` | Every platform. A moved tab keeps its caption, image index, hint, state, colour, tag and name. |
| `FrameAt` | Windows only. The screen points are device pixels, as GetCursorPos returns them. |
| `InsertIndexAt` | Windows only. The screen points are device pixels, as GetCursorPos returns them. |
| `DockAt` | Windows only. The screen points are device pixels, as GetCursorPos returns them. |
| `MoveTab` | Every platform. A moved tab keeps its caption, image index, hint, state, colour, tag and name. |
| `UpdateFrame` | Applies or removes the frame again, for example after a change of the DWM composition. |

## Method details

### FrameOfForm

Every platform. A moved tab keeps its caption, image index, hint, state, colour, tag and name.

```pascal
class function FrameOfForm(aForm: TCommonCustomForm): TsgcFMXNavigationTabbedForm;
```

```cpp
static TsgcFMXNavigationTabbedForm * __fastcall FrameOfForm(TCommonCustomForm * aForm);
```

### FrameAt

Windows only. The screen points are device pixels, as GetCursorPos returns them.

```pascal
class function FrameAt(const aScreenPoint: TPoint; aExclude: TsgcFMXNavigationTabbedForm = nil): TsgcFMXNavigationTabbedForm;
```

```cpp
static TsgcFMXNavigationTabbedForm * __fastcall FrameAt(const TPoint &aScreenPoint, TsgcFMXNavigationTabbedForm * aExclude = nil);
```

### InsertIndexAt

Windows only. The screen points are device pixels, as GetCursorPos returns them.

```pascal
function InsertIndexAt(const aScreenPoint: TPoint): Integer;
```

```cpp
int __fastcall InsertIndexAt(const TPoint &aScreenPoint);
```

### DockAt

Windows only. The screen points are device pixels, as GetCursorPos returns them.

```pascal
function DockAt(const aScreenPoint: TPoint): Boolean;
```

```cpp
bool __fastcall DockAt(const TPoint &aScreenPoint);
```

### MoveTab

Every platform. A moved tab keeps its caption, image index, hint, state, colour, tag and name.

```pascal
function MoveTab(aIndex: Integer; aTarget: TsgcFMXNavigationTabbedForm; aInsertIndex: Integer = -1): Boolean;
```

```cpp
bool __fastcall MoveTab(int aIndex, TsgcFMXNavigationTabbedForm * aTarget, int aInsertIndex = -1);
```

### UpdateFrame

Applies or removes the frame again, for example after a change of the DWM composition.

```pascal
procedure UpdateFrame;
```

```cpp
void __fastcall UpdateFrame();
```

