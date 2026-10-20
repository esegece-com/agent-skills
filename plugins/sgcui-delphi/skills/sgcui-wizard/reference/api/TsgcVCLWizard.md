# TsgcVCLWizard

unit: sgcWizard_VCL

Add `sgcWizard_VCL` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `PageCount: Integer (read-only)` | `Integer` | `__property int PageCount /* read-only */;` |
| `Pages[Index: Integer]: TsgcVCLWizardPage (read-only)` | [TsgcVCLWizardPage](../types/TsgcVCLWizardPage.md) | `__property TsgcVCLWizardPage * Pages[Index: Integer] /* read-only */;` |
| `ActivePage: TsgcVCLWizardPage` | [TsgcVCLWizardPage](../types/TsgcVCLWizardPage.md) | `__property TsgcVCLWizardPage * ActivePage;` |
| `Stepper: TsgcVCLStepper (read-only)` | [TsgcVCLStepper](../types/TsgcVCLStepper.md) | `__property TsgcVCLStepper * Stepper /* read-only */;` |
| `ButtonBar: TsgcVCLWizardButtonBar (read-only)` | [TsgcVCLWizardButtonBar](../types/TsgcVCLWizardButtonBar.md) | `__property TsgcVCLWizardButtonBar * ButtonBar /* read-only */;` |
| `ActivePageIndex: Integer` | `Integer` | `__property int ActivePageIndex;` |
| `StepperPosition: TsgcWizardStepperPosition` | [TsgcWizardStepperPosition](../types/TsgcWizardStepperPosition.md) | `__property TsgcWizardStepperPosition StepperPosition;` |
| `BackCaption: string` | `string` | `__property UnicodeString BackCaption;` |
| `NextCaption: string` | `string` | `__property UnicodeString NextCaption;` |
| `FinishCaption: string` | `string` | `__property UnicodeString FinishCaption;` |
| `CancelCaption: string` | `string` | `__property UnicodeString CancelCaption;` |
| `ShowCancel: Boolean` | `Boolean` | `__property bool ShowCancel;` |
| `Theme: TsgcUITheme` | [TsgcUITheme](../types/TsgcUITheme.md) | `__property TsgcUITheme Theme;` |
| `AccentColor: TsgcUIColor` | `TsgcUIColor` | `__property TsgcUIColor AccentColor;` |
| `AccessibleName: string` | `string` | `__property UnicodeString AccessibleName;` |
| `AccessibleDescription: string` | `string` | `__property UnicodeString AccessibleDescription;` |
| `Align` |  | `__property Align;` |
| `Anchors: TAnchors` | `TAnchors` | `__property TAnchors Anchors;` |
| `BiDiMode: TBiDiMode` | `TBiDiMode` | `__property TBiDiMode BiDiMode;` |
| `ParentBiDiMode: Boolean` | `Boolean` | `__property bool ParentBiDiMode;` |
| `Constraints: TSizeConstraints` | `TSizeConstraints` | `__property TSizeConstraints * Constraints;` |
| `Enabled: Boolean` | `Boolean` | `__property bool Enabled;` |
| `Font: TFont` | `TFont` | `__property TFont * Font;` |
| `ParentFont: Boolean` | `Boolean` | `__property bool ParentFont;` |
| `ShowHint: Boolean` | `Boolean` | `__property bool ShowHint;` |
| `ParentShowHint: Boolean` | `Boolean` | `__property bool ParentShowHint;` |
| `TabOrder: TTabOrder` | `TTabOrder` | `__property TTabOrder TabOrder;` |
| `TabStop: Boolean` | `Boolean` | `__property bool TabStop;` |
| `Visible: Boolean` | `Boolean` | `__property bool Visible;` |

## Events

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `OnBeforePageChange: TsgcWizardPageChangeEvent` | [TsgcWizardPageChangeEvent](../types/TsgcWizardPageChangeEvent.md) | `__property TsgcWizardPageChangeEvent OnBeforePageChange;` |
| `OnPageChanged: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnPageChanged;` |
| `OnFinish: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnFinish;` |
| `OnCancel: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnCancel;` |

## Methods

Delphi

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

C++Builder

```cpp
void __fastcall SetChildOrder(TComponent * Child, int Order);
bool __fastcall Next();
bool __fastcall Back();
bool __fastcall GoToPage(int aIndex);
bool __fastcall Finish();
void __fastcall Cancel();
int __fastcall NextPageIndex(int aIndex);
int __fastcall PrevPageIndex(int aIndex);
bool __fastcall IsLastPage();
int __fastcall IndexOfPage(TsgcVCLWizardPage * aPage);
TsgcVCLWizardPage * __fastcall AddPage(const UnicodeString aCaption, TComponent * aOwner = nil);
TsgcUIAccElement * __fastcall GetAccRoot();
```

