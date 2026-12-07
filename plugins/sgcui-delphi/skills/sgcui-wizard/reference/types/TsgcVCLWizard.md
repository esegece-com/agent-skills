# TsgcVCLWizard

kind: class
unit: sgcWizard_VCL

## Properties

| Delphi | Type |
| --- | --- |
| `Transitioning: Boolean (read-only)` | `Boolean` |
| `SummaryPage: TsgcVCLWizardSummaryPage (read-only)` | [TsgcVCLWizardSummaryPage](./TsgcVCLWizardSummaryPage.md) |
| `ReturnToSummary: Boolean (read-only)` | `Boolean` |
| `PageCount: Integer (read-only)` | `Integer` |
| `Pages[Index: Integer]: TsgcVCLWizardPage (read-only)` | [TsgcVCLWizardPage](./TsgcVCLWizardPage.md) |
| `ActivePage: TsgcVCLWizardPage` | [TsgcVCLWizardPage](./TsgcVCLWizardPage.md) |
| `Stepper: TsgcVCLStepper (read-only)` | [TsgcVCLStepper](./TsgcVCLStepper.md) |
| `ButtonBar: TsgcVCLWizardButtonBar (read-only)` | [TsgcVCLWizardButtonBar](./TsgcVCLWizardButtonBar.md) |
| `ActivePageIndex: Integer` | `Integer` |
| `StepperPosition: TsgcWizardStepperPosition` | [TsgcWizardStepperPosition](./TsgcWizardStepperPosition.md) |
| `BackCaption: string` | `string` |
| `NextCaption: string` | `string` |
| `FinishCaption: string` | `string` |
| `CancelCaption: string` | `string` |
| `ShowCancel: Boolean` | `Boolean` |
| `HelpCaption: string` | `string` |
| `ShowHelp: Boolean` | `Boolean` |
| `Watermark: TPicture` | `TPicture` |
| `ShowPageHeader: Boolean` | `Boolean` |
| `Theme: TsgcUITheme` | [TsgcUITheme](./TsgcUITheme.md) |
| `AccentColor: TsgcUIColor` | `TsgcUIColor` |
| `AccessibleName: string` | `string` |
| `AccessibleDescription: string` | `string` |
| `Transition: TsgcWizardTransition` | [TsgcWizardTransition](./TsgcWizardTransition.md) |
| `TransitionDuration: Integer` | `Integer` |
| `ReduceMotion: TsgcWizardReduceMotion` | [TsgcWizardReduceMotion](./TsgcWizardReduceMotion.md) |
| `Align` |  |
| `Anchors: TAnchors` | `TAnchors` |
| `BiDiMode: TBiDiMode` | `TBiDiMode` |
| `ParentBiDiMode: Boolean` | `Boolean` |
| `Constraints: TSizeConstraints` | `TSizeConstraints` |
| `Enabled: Boolean` | `Boolean` |
| `Font: TFont` | `TFont` |
| `ParentFont: Boolean` | `Boolean` |
| `ShowHint: Boolean` | `Boolean` |
| `ParentShowHint: Boolean` | `Boolean` |
| `TabOrder: TTabOrder` | `TTabOrder` |
| `TabStop: Boolean` | `Boolean` |
| `Visible: Boolean` | `Boolean` |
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
| `OnHelp: TNotifyEvent` | `TNotifyEvent` |
| `OnTransitionStart: TsgcWizardTransitionEvent` | [TsgcWizardTransitionEvent](./TsgcWizardTransitionEvent.md) |
| `OnTransitionEnd: TsgcWizardTransitionEvent` | [TsgcWizardTransitionEvent](./TsgcWizardTransitionEvent.md) |
| `OnGetSummaryItems: TsgcWizardSummaryItemsEvent` | [TsgcWizardSummaryItemsEvent](./TsgcWizardSummaryItemsEvent.md) |
| `OnSummaryEdit: TsgcWizardSummaryEditEvent` | [TsgcWizardSummaryEditEvent](./TsgcWizardSummaryEditEvent.md) |

## Methods

```pascal
procedure SetChildOrder(Child: TComponent; Order: Integer);
procedure FinishTransition;
function SummaryEdit(aPage: TsgcVCLWizardPage): Boolean;
function Next: Boolean;
function Back: Boolean;
function GoToPage(aIndex: Integer): Boolean;
function Finish: Boolean;
procedure Cancel;
function NextPageIndex(aIndex: Integer): Integer;
function PrevPageIndex(aIndex: Integer): Integer;
function IsLastPage: Boolean;
function IndexOfPage(aPage: TsgcVCLWizardPage): Integer;
function AddPage(const aCaption: string; aOwner: TComponent = nil): TsgcVCLWizardPage;
function GetAccRoot: TsgcUIAccElement;
```

