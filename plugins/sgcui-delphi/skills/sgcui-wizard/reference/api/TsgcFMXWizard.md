# TsgcFMXWizard

unit: sgcWizard_FMX

Add `sgcWizard_FMX` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `PageCount: Integer (read-only)` | `Integer` | `__property int PageCount /* read-only */;` |
| `Pages[Index: Integer]: TsgcFMXWizardPage (read-only)` | [TsgcFMXWizardPage](../types/TsgcFMXWizardPage.md) | `__property TsgcFMXWizardPage * Pages[Index: Integer] /* read-only */;` |
| `ActivePage: TsgcFMXWizardPage` | [TsgcFMXWizardPage](../types/TsgcFMXWizardPage.md) | `__property TsgcFMXWizardPage * ActivePage;` |
| `Stepper: TsgcFMXStepper (read-only)` | [TsgcFMXStepper](../types/TsgcFMXStepper.md) | `__property TsgcFMXStepper * Stepper /* read-only */;` |
| `ButtonBar: TsgcFMXWizardButtonBar (read-only)` | [TsgcFMXWizardButtonBar](../types/TsgcFMXWizardButtonBar.md) | `__property TsgcFMXWizardButtonBar * ButtonBar /* read-only */;` |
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
| `CanFocus` |  | `__property CanFocus;` |
| `ClipChildren: Boolean` | `Boolean` | `__property bool ClipChildren;` |
| `Enabled: Boolean` | `Boolean` | `__property bool Enabled;` |
| `Height` |  | `__property Height;` |
| `HitTest` |  | `__property HitTest;` |
| `Margins` |  | `__property Margins;` |
| `Opacity` |  | `__property Opacity;` |
| `Padding` |  | `__property Padding;` |
| `PopupMenu` |  | `__property PopupMenu;` |
| `Position` |  | `__property Position;` |
| `Size` |  | `__property Size;` |
| `TabOrder: TTabOrder` | `TTabOrder` | `__property TTabOrder TabOrder;` |
| `TabStop: Boolean` | `Boolean` | `__property bool TabStop;` |
| `Visible: Boolean` | `Boolean` | `__property bool Visible;` |
| `Width` |  | `__property Width;` |
| `ParentShowHint: Boolean` | `Boolean` | `__property bool ParentShowHint;` |
| `ShowHint: Boolean` | `Boolean` | `__property bool ShowHint;` |

## Events

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `OnBeforePageChange: TsgcWizardPageChangeEvent` | [TsgcWizardPageChangeEvent](../types/TsgcWizardPageChangeEvent.md) | `__property TsgcWizardPageChangeEvent OnBeforePageChange;` |
| `OnPageChanged: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnPageChanged;` |
| `OnFinish: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnFinish;` |
| `OnCancel: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnCancel;` |
| `OnEnter: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnEnter;` |
| `OnExit: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnExit;` |
| `OnKeyDown: TKeyEvent` | `TKeyEvent` | `__property TKeyEvent OnKeyDown;` |
| `OnKeyUp: TKeyEvent` | `TKeyEvent` | `__property TKeyEvent OnKeyUp;` |
| `OnResize: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnResize;` |

## Methods

Delphi

```pascal
function Next: Boolean;
function Back: Boolean;
function GoToPage(aIndex: Integer): Boolean;
function Finish: Boolean;
procedure Cancel;
function NextPageIndex(aIndex: Integer): Integer;
function PrevPageIndex(aIndex: Integer): Integer;
function IsLastPage: Boolean;
function IndexOfPage(aPage: TsgcFMXWizardPage): Integer;
function AddPage(const aCaption: string; aOwner: TComponent = nil) : TsgcFMXWizardPage;
function GetAccRoot: TsgcUIAccElement;
```

C++Builder

```cpp
bool __fastcall Next();
bool __fastcall Back();
bool __fastcall GoToPage(int aIndex);
bool __fastcall Finish();
void __fastcall Cancel();
int __fastcall NextPageIndex(int aIndex);
int __fastcall PrevPageIndex(int aIndex);
bool __fastcall IsLastPage();
int __fastcall IndexOfPage(TsgcFMXWizardPage * aPage);
TsgcFMXWizardPage * __fastcall AddPage(const UnicodeString aCaption, TComponent * aOwner = nil);
TsgcUIAccElement * __fastcall GetAccRoot();
```

