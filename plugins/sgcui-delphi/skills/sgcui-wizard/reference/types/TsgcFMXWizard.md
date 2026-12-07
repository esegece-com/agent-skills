# TsgcFMXWizard

kind: class
unit: sgcWizard_FMX

## Properties

| Delphi | Type |
| --- | --- |
| `Transitioning: Boolean (read-only)` | `Boolean` |
| `SummaryPage: TsgcFMXWizardSummaryPage (read-only)` | [TsgcFMXWizardSummaryPage](./TsgcFMXWizardSummaryPage.md) |
| `ReturnToSummary: Boolean (read-only)` | `Boolean` |
| `PageCount: Integer (read-only)` | `Integer` |
| `Pages[Index: Integer]: TsgcFMXWizardPage (read-only)` | [TsgcFMXWizardPage](./TsgcFMXWizardPage.md) |
| `ActivePage: TsgcFMXWizardPage` | [TsgcFMXWizardPage](./TsgcFMXWizardPage.md) |
| `Stepper: TsgcFMXStepper (read-only)` | [TsgcFMXStepper](./TsgcFMXStepper.md) |
| `ButtonBar: TsgcFMXWizardButtonBar (read-only)` | [TsgcFMXWizardButtonBar](./TsgcFMXWizardButtonBar.md) |
| `ActivePageIndex: Integer` | `Integer` |
| `StepperPosition: TsgcWizardStepperPosition` | [TsgcWizardStepperPosition](./TsgcWizardStepperPosition.md) |
| `BackCaption: string` | `string` |
| `NextCaption: string` | `string` |
| `FinishCaption: string` | `string` |
| `CancelCaption: string` | `string` |
| `ShowCancel: Boolean` | `Boolean` |
| `Theme: TsgcUITheme` | [TsgcUITheme](./TsgcUITheme.md) |
| `AccentColor: TsgcUIColor` | `TsgcUIColor` |
| `AccessibleName: string` | `string` |
| `AccessibleDescription: string` | `string` |
| `Transition: TsgcWizardTransition` | [TsgcWizardTransition](./TsgcWizardTransition.md) |
| `TransitionDuration: Integer` | `Integer` |
| `ReduceMotion: TsgcWizardReduceMotion` | [TsgcWizardReduceMotion](./TsgcWizardReduceMotion.md) |
| `Align` |  |
| `Anchors: TAnchors` | `TAnchors` |
| `CanFocus` |  |
| `ClipChildren: Boolean` | `Boolean` |
| `Enabled: Boolean` | `Boolean` |
| `Height` |  |
| `HitTest` |  |
| `Margins` |  |
| `Opacity` |  |
| `Padding` |  |
| `PopupMenu` |  |
| `Position` |  |
| `Size` |  |
| `TabOrder: TTabOrder` | `TTabOrder` |
| `TabStop: Boolean` | `Boolean` |
| `Visible: Boolean` | `Boolean` |
| `Width` |  |
| `ParentShowHint: Boolean` | `Boolean` |
| `ShowHint: Boolean` | `Boolean` |
| `ShowSummary: Boolean` | `Boolean` |
| `SummaryTitle: string` | `string` |
| `SummaryCaption: string` | `string` |

## Events

| Delphi | Type |
| --- | --- |
| `OnBeforePageChange: TsgcWizardPageChangeEvent` | [TsgcWizardPageChangeEvent](./TsgcWizardPageChangeEvent.md) |
| `OnPageChanged: TNotifyEvent` | `TNotifyEvent` |
| `OnFinish: TNotifyEvent` | `TNotifyEvent` |
| `OnCancel: TNotifyEvent` | `TNotifyEvent` |
| `OnTransitionStart: TsgcWizardTransitionEvent` | [TsgcWizardTransitionEvent](./TsgcWizardTransitionEvent.md) |
| `OnTransitionEnd: TsgcWizardTransitionEvent` | [TsgcWizardTransitionEvent](./TsgcWizardTransitionEvent.md) |
| `OnGetSummaryItems: TsgcWizardSummaryItemsEvent` | [TsgcWizardSummaryItemsEvent](./TsgcWizardSummaryItemsEvent.md) |
| `OnSummaryEdit: TsgcWizardSummaryEditEvent` | [TsgcWizardSummaryEditEvent](./TsgcWizardSummaryEditEvent.md) |
| `OnEnter: TNotifyEvent` | `TNotifyEvent` |
| `OnExit: TNotifyEvent` | `TNotifyEvent` |
| `OnKeyDown: TKeyEvent` | `TKeyEvent` |
| `OnKeyUp: TKeyEvent` | `TKeyEvent` |
| `OnResize: TNotifyEvent` | `TNotifyEvent` |

## Methods

```pascal
procedure FinishTransition;
function SummaryEdit(aPage: TsgcFMXWizardPage): Boolean;
function Next: Boolean;
function Back: Boolean;
function GoToPage(aIndex: Integer): Boolean;
function Finish: Boolean;
procedure Cancel;
function NextPageIndex(aIndex: Integer): Integer;
function PrevPageIndex(aIndex: Integer): Integer;
function IsLastPage: Boolean;
function IndexOfPage(aPage: TsgcFMXWizardPage): Integer;
function AddPage(const aCaption: string; aOwner: TComponent = nil): TsgcFMXWizardPage;
function GetAccRoot: TsgcUIAccElement;
```

