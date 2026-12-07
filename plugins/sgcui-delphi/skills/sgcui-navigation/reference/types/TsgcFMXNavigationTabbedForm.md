# TsgcFMXNavigationTabbedForm

kind: class
unit: sgcNavigation_TabbedForm_FMX

## Properties

| Delphi | Type |
| --- | --- |
| `Tabs: TsgcFMXNavigationTabs` | [TsgcFMXNavigationTabs](./TsgcFMXNavigationTabs.md) |
| `Notebook: TsgcFMXNavigationNotebook` | [TsgcFMXNavigationNotebook](./TsgcFMXNavigationNotebook.md) |
| `TearOffMode: TsgcFMXNavigationTabTearOffMode` | [TsgcFMXNavigationTabTearOffMode](./TsgcFMXNavigationTabTearOffMode.md) |
| `ShowCaption: Boolean` | `Boolean` |
| `Applied: Boolean (read-only)` | `Boolean` |
| `Form: TCommonCustomForm (read-only)` | `TCommonCustomForm` |
| `Model: TsgcUIFormFrameModel (read-only)` | [TsgcUIFormFrameModel](./TsgcUIFormFrameModel.md) |
| `TitleBar: TsgcUIFMXFormTitleBar (read-only)` | [TsgcUIFMXFormTitleBar](./TsgcUIFMXFormTitleBar.md) |
| `Enabled: Boolean` | `Boolean` |
| `TitleBarHeight: Integer` | `Integer` |
| `ShowIcon: Boolean` | `Boolean` |
| `CaptionAlignment: TsgcUIFrameCaptionAlignment` | [TsgcUIFrameCaptionAlignment](./TsgcUIFrameCaptionAlignment.md) |
| `Theme: TsgcUITheme` | [TsgcUITheme](./TsgcUITheme.md) |

## Events

| Delphi | Type |
| --- | --- |
| `OnCreateTearOffForm: TsgcFMXNavigationTearOffFormEvent` | [TsgcFMXNavigationTearOffFormEvent](./TsgcFMXNavigationTearOffFormEvent.md) |
| `OnHitTest: TsgcUIFMXFormFrameHitEvent` | [TsgcUIFMXFormFrameHitEvent](./TsgcUIFMXFormFrameHitEvent.md) |
| `OnPaintTitleBar: TsgcUIFMXFormFramePaintEvent` | [TsgcUIFMXFormFramePaintEvent](./TsgcUIFMXFormFramePaintEvent.md) |

## Methods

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

