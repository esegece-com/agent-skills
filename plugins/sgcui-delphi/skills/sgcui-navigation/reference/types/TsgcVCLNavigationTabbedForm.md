# TsgcVCLNavigationTabbedForm

kind: class
unit: sgcNavigation_TabbedForm_VCL

## Properties

| Delphi | Type |
| --- | --- |
| `Tabs: TsgcVCLNavigationTabs` | [TsgcVCLNavigationTabs](./TsgcVCLNavigationTabs.md) |
| `Notebook: TsgcVCLNavigationNotebook` | [TsgcVCLNavigationNotebook](./TsgcVCLNavigationNotebook.md) |
| `TearOffMode: TsgcNavigationTabTearOffMode` | [TsgcNavigationTabTearOffMode](./TsgcNavigationTabTearOffMode.md) |
| `ShowCaption: Boolean` | `Boolean` |
| `Applied: Boolean (read-only)` | `Boolean` |
| `Form: TCustomForm (read-only)` | `TCustomForm` |
| `Model: TsgcUIFormFrameModel (read-only)` | [TsgcUIFormFrameModel](./TsgcUIFormFrameModel.md) |
| `TitleBar: TsgcUIVCLFormTitleBar (read-only)` | [TsgcUIVCLFormTitleBar](./TsgcUIVCLFormTitleBar.md) |
| `Enabled: Boolean` | `Boolean` |
| `TitleBarHeight: Integer` | `Integer` |
| `ShowIcon: Boolean` | `Boolean` |
| `CaptionAlignment: TsgcUIFrameCaptionAlignment` | [TsgcUIFrameCaptionAlignment](./TsgcUIFrameCaptionAlignment.md) |
| `Theme: TsgcUITheme` | [TsgcUITheme](./TsgcUITheme.md) |

## Events

| Delphi | Type |
| --- | --- |
| `OnCreateTearOffForm: TsgcVCLNavigationTearOffFormEvent` | [TsgcVCLNavigationTearOffFormEvent](./TsgcVCLNavigationTearOffFormEvent.md) |
| `OnHitTest: TsgcUIVCLFormFrameHitEvent` | [TsgcUIVCLFormFrameHitEvent](./TsgcUIVCLFormFrameHitEvent.md) |
| `OnPaintTitleBar: TsgcUIVCLFormFramePaintEvent` | [TsgcUIVCLFormFramePaintEvent](./TsgcUIVCLFormFramePaintEvent.md) |

## Methods

```pascal
class function FrameOfForm(aForm: TCustomForm): TsgcVCLNavigationTabbedForm;
class function FrameAt(const aScreenPoint: TPoint; aExclude: TsgcVCLNavigationTabbedForm = nil): TsgcVCLNavigationTabbedForm;
function InsertIndexAt(const aScreenPoint: TPoint): Integer;
function MoveTab(aIndex: Integer; aTarget: TsgcVCLNavigationTabbedForm; aInsertIndex: Integer = -1): Boolean;
function DockAt(const aScreenPoint: TPoint): Boolean;
procedure UpdateFrame;
```

