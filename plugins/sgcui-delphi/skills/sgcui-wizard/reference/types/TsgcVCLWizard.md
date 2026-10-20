# TsgcVCLWizard

kind: class
unit: sgcWizard_VCL

## Properties

| Delphi | Type |
| --- | --- |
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
| `Theme: TsgcUITheme` | [TsgcUITheme](./TsgcUITheme.md) |
| `AccentColor: TsgcUIColor` | `TsgcUIColor` |
| `AccessibleName: string` | `string` |
| `AccessibleDescription: string` | `string` |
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

## Events

| Delphi | Type |
| --- | --- |
| `OnBeforePageChange: TsgcWizardPageChangeEvent` | [TsgcWizardPageChangeEvent](./TsgcWizardPageChangeEvent.md) |
| `OnPageChanged: TNotifyEvent` | `TNotifyEvent` |
| `OnFinish: TNotifyEvent` | `TNotifyEvent` |
| `OnCancel: TNotifyEvent` | `TNotifyEvent` |

## Methods

```pascal
procedure SetChildOrder(Child: TComponent; Order: Integer);
function Next: Boolean;
function Back: Boolean;
function GoToPage(aIndex: Integer): Boolean;
function Finish: Boolean;
procedure Cancel;
function NextPageIndex(aIndex: Integer): Integer;
function PrevPageIndex(aIndex: Integer): Integer;
function IsLastPage: Boolean;
function IndexOfPage(aPage: TsgcVCLWizardPage): Integer;
function AddPage(const aCaption: string; aOwner: TComponent = nil) : TsgcVCLWizardPage;
function GetAccRoot: TsgcUIAccElement;
```

