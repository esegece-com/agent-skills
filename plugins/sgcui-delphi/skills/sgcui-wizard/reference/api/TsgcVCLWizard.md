# TsgcVCLWizard

unit: sgcWizard_VCL

Add `sgcWizard_VCL` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcWizard_VCL

**TsgcVCLWizard** is the VCL wizard, Windows only. Its pages are the TsgcVCLWizardPage child controls, the stepper band shows one step per page and the button bar moves between them. It inherits from TCustomControl and publishes Align, Anchors, Constraints, Enabled, Font, ParentFont, ShowHint, ParentShowHint, TabOrder, TabStop and Visible.

### Example

```pascal
uses
  SysUtils, Forms, Classes, Controls, StdCtrls, Dialogs,
  sgcUICore_Theme, sgcWizard_Model, sgcWizard_VCL;

procedure TFeaturesForm.BuildPages;
var
  oPage: TsgcVCLWizardPage;
begin
  Wizard := TsgcVCLWizard.Create(Self);
  Wizard.Parent := Self;
  Wizard.Align := alClient;

  oPage := Wizard.AddPage('Welcome');
  chkSkipOptions := TCheckBox.Create(Self);
  chkSkipOptions.Parent := oPage;
  chkSkipOptions.SetBounds(24, 24, 240, 20);
  chkSkipOptions.Caption := 'Use the default options';
  chkSkipOptions.OnClick := SkipClick;

  oPage := Wizard.AddPage('Account');
  txtEmail := TEdit.Create(Self);
  txtEmail.Parent := oPage;
  txtEmail.SetBounds(24, 24, 240, 24);

  Wizard.AddPage('Options');
  Wizard.AddPage('Summary');

  Wizard.StepperPosition := wspTop;
  Wizard.OnBeforePageChange := WizardBeforePageChange;
  Wizard.OnFinish := WizardFinish;
  Wizard.OnCancel := WizardCancel;
  Wizard.ActivePageIndex := 0;
end;
```

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `Transitioning: Boolean (read-only)` | `Boolean` | `__property bool Transitioning /* read-only */;` | Public, read only. True while a transition animates. |
| `SummaryPage: TsgcVCLWizardSummaryPage (read-only)` | [TsgcVCLWizardSummaryPage](../types/TsgcVCLWizardSummaryPage.md) | `__property TsgcVCLWizardSummaryPage * SummaryPage /* read-only */;` | Public, read only. The generated summary page, nil while ShowSummary is False. See TsgcVCLWizardSummary. |
| `ReturnToSummary: Boolean (read-only)` | `Boolean` | `__property bool ReturnToSummary /* read-only */;` | Public, read only. True after an Edit link of the summary was used, until the summary is shown again. |
| `PageCount: Integer (read-only)` | `Integer` | `__property int PageCount /* read-only */;` | Public, read only. The number of pages. |
| `Pages[Index: Integer]: TsgcVCLWizardPage (read-only)` | [TsgcVCLWizardPage](../types/TsgcVCLWizardPage.md) | `__property TsgcVCLWizardPage * Pages[Index: Integer] /* read-only */;` | Public, read only. The pages, in control order. |
| `ActivePage: TsgcVCLWizardPage` | [TsgcVCLWizardPage](../types/TsgcVCLWizardPage.md) | `__property TsgcVCLWizardPage * ActivePage;` | Public. The visible page, or nil. Setting it switches the page without events. |
| `Stepper: TsgcVCLStepper (read-only)` | [TsgcVCLStepper](../types/TsgcVCLStepper.md) | `__property TsgcVCLStepper * Stepper /* read-only */;` | Public, read only. The internal stepper band. |
| `ButtonBar: TsgcVCLWizardButtonBar (read-only)` | [TsgcVCLWizardButtonBar](../types/TsgcVCLWizardButtonBar.md) | `__property TsgcVCLWizardButtonBar * ButtonBar /* read-only */;` | Public, read only. The internal button bar. ButtonCount, Buttons, ButtonRect and ButtonAt describe the buttons as they are drawn. |
| `ActivePageIndex: Integer` | `Integer` | `__property int ActivePageIndex;` | The index of the visible page. Setting it by code switches the page directly, without events. Default 0. |
| `StepperPosition: TsgcWizardStepperPosition` | [TsgcWizardStepperPosition](../types/TsgcWizardStepperPosition.md) | `__property TsgcWizardStepperPosition StepperPosition;` | wspTop (default) shows a horizontal stepper band at the top, wspLeft a vertical band on the left, wspNone hides it. See Stepper layout. |
| `BackCaption: string` | `string` | `__property UnicodeString BackCaption;` | The captions of the buttons. Defaults Back, Next, Finish and Cancel. They are stored only when changed. See Button captions. |
| `NextCaption: string` | `string` | `__property UnicodeString NextCaption;` | The captions of the buttons. Defaults Back, Next, Finish and Cancel. They are stored only when changed. See Button captions. |
| `FinishCaption: string` | `string` | `__property UnicodeString FinishCaption;` | The captions of the buttons. Defaults Back, Next, Finish and Cancel. They are stored only when changed. See Button captions. |
| `CancelCaption: string` | `string` | `__property UnicodeString CancelCaption;` | The captions of the buttons. Defaults Back, Next, Finish and Cancel. They are stored only when changed. See Button captions. |
| `ShowCancel: Boolean` | `Boolean` | `__property bool ShowCancel;` | Shows the Cancel button. Default True. |
| `HelpCaption: string` | `string` | `__property UnicodeString HelpCaption;` |  |
| `ShowHelp: Boolean` | `Boolean` | `__property bool ShowHelp;` |  |
| `Watermark: TPicture` | `TPicture` | `__property TPicture * Watermark;` |  |
| `ShowPageHeader: Boolean` | `Boolean` | `__property bool ShowPageHeader;` |  |
| `Theme: TsgcUITheme` | [TsgcUITheme](../types/TsgcUITheme.md) | `__property TsgcUITheme Theme;` | utDefault (default, follows the application theme), utLight, utDark or utCustom. The wizard pushes it into the band, the button bar and the child controls of the pages. See Themes. |
| `AccentColor: TsgcUIColor` | `TsgcUIColor` | `__property TsgcUIColor AccentColor;` | A $AARRGGBB accent for the active and completed steps, the done connectors and the default button. 0 (default) uses the accent of the theme. |
| `AccessibleName: string` | `string` | `__property UnicodeString AccessibleName;` |  |
| `AccessibleDescription: string` | `string` | `__property UnicodeString AccessibleDescription;` |  |
| `Transition: TsgcWizardTransition` | [TsgcWizardTransition](../types/TsgcWizardTransition.md) | `__property TsgcWizardTransition Transition;` | wtNone (default), wtSlide, wtFade or wtSlideFade. The animation of the page changes made by the navigation. See Page transitions. |
| `TransitionDuration: Integer` | `Integer` | `__property int TransitionDuration;` | The length of a transition in milliseconds. Default 200. 0 turns the animation off. |
| `ReduceMotion: TsgcWizardReduceMotion` | [TsgcWizardReduceMotion](../types/TsgcWizardReduceMotion.md) | `__property TsgcWizardReduceMotion ReduceMotion;` | wrmSystem (default) follows the system setting, wrmReduce never animates, wrmAnimate always animates. |
| `Align` |  | `__property Align;` |  |
| `Anchors: TAnchors` | `TAnchors` | `__property TAnchors Anchors;` |  |
| `BiDiMode: TBiDiMode` | `TBiDiMode` | `__property TBiDiMode BiDiMode;` |  |
| `ParentBiDiMode: Boolean` | `Boolean` | `__property bool ParentBiDiMode;` |  |
| `Constraints: TSizeConstraints` | `TSizeConstraints` | `__property TSizeConstraints * Constraints;` |  |
| `Enabled: Boolean` | `Boolean` | `__property bool Enabled;` |  |
| `Font: TFont` | `TFont` | `__property TFont * Font;` |  |
| `ParentFont: Boolean` | `Boolean` | `__property bool ParentFont;` |  |
| `ShowHint: Boolean` | `Boolean` | `__property bool ShowHint;` |  |
| `ParentShowHint: Boolean` | `Boolean` | `__property bool ParentShowHint;` |  |
| `TabOrder: TTabOrder` | `TTabOrder` | `__property TTabOrder TabOrder;` |  |
| `TabStop: Boolean` | `Boolean` | `__property bool TabStop;` |  |
| `Visible: Boolean` | `Boolean` | `__property bool Visible;` |  |
| `ShowSummary: Boolean` | `Boolean` | `__property bool ShowSummary;` | Adds a generated read only summary page as the last page. Default False. See Summary page. |
| `SummaryTitle: string` | `string` | `__property UnicodeString SummaryTitle;` | The heading of the summary page. Empty uses the localized default. |
| `SummaryCaption: string` | `string` | `__property UnicodeString SummaryCaption;` | The caption of the summary step. Empty uses the localized default. |

## Events

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `OnBeforePageChange: TsgcWizardPageChangeEvent` | [TsgcWizardPageChangeEvent](../types/TsgcWizardPageChangeEvent.md) | `__property TsgcWizardPageChangeEvent OnBeforePageChange;` | Before every change by Next, Back, GoToPage, Finish or a click on a step. aFromIndex, aToIndex and var aAllow: set aAllow to False to stay on the page. aToIndex = PageCount means Finish. See Validation. |
| `OnPageChanged: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnPageChanged;` | After the page changed. |
| `OnFinish: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnFinish;` | After Finish was allowed. See Finish and Cancel. |
| `OnCancel: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnCancel;` | Cancel, the Cancel button or Escape. |
| `OnHelp: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnHelp;` |  |
| `OnTransitionStart: TsgcWizardTransitionEvent` | [TsgcWizardTransitionEvent](../types/TsgcWizardTransitionEvent.md) | `__property TsgcWizardTransitionEvent OnTransitionStart;` | A transition starts, after OnBeforePageChange and before OnPageChanged. aFromIndex and aToIndex are the pages. |
| `OnTransitionEnd: TsgcWizardTransitionEvent` | [TsgcWizardTransitionEvent](../types/TsgcWizardTransitionEvent.md) | `__property TsgcWizardTransitionEvent OnTransitionEnd;` | The transition ended. |
| `OnGetSummaryItems: TsgcWizardSummaryItemsEvent` | [TsgcWizardSummaryItemsEvent](../types/TsgcWizardSummaryItemsEvent.md) | `__property TsgcWizardSummaryItemsEvent OnGetSummaryItems;` | Fires for every page of the summary: add, change or delete the lines of aItems. |
| `OnSummaryEdit: TsgcWizardSummaryEditEvent` | [TsgcWizardSummaryEditEvent](../types/TsgcWizardSummaryEditEvent.md) | `__property TsgcWizardSummaryEditEvent OnSummaryEdit;` | The Edit link of the page aPage was used. var aAllow False stays on the summary. |

## Methods

Delphi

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

C++Builder

```cpp
void __fastcall SetChildOrder(TComponent * Child, int Order);
void __fastcall FinishTransition();
bool __fastcall SummaryEdit(TsgcVCLWizardPage * aPage);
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

| Methods | Description |
| --- | --- |
| `FinishTransition` | Ends a running transition at once and fires OnTransitionEnd. |
| `SummaryEdit` | The Edit link of the summary: fires OnSummaryEdit and, when allowed, changes to aPage. Next then returns to the summary. |
| `Next` | Moves to the next page that is not skipped, firing OnBeforePageChange and OnPageChanged. On the last page it calls Finish. True when the page changed or the wizard finished. |
| `Back` | Moves to the previous page that is not skipped, with the same events. |
| `GoToPage` | Moves to any page that is not skipped, with the same events. False for a skipped page or an index out of range. |
| `Finish` | Fires OnBeforePageChange with aToIndex = PageCount and, when allowed, OnFinish. |
| `Cancel` | Fires OnCancel. |
| `NextPageIndex` | The next or previous page after aIndex that is not skipped, -1 when none. |
| `PrevPageIndex` | The next or previous page after aIndex that is not skipped, -1 when none. |
| `IsLastPage` | True when no page after the active one can be reached, so Next shows Finish. |
| `IndexOfPage` | The index of a page, -1 when it is not a page of this wizard. |
| `AddPage` | Creates a page with that Caption, owned by aOwner (nil uses the owner of the wizard), and places it last. |

## Method details

### FinishTransition

Ends a running transition at once and fires OnTransitionEnd.

```pascal
procedure FinishTransition;
```

```cpp
void __fastcall FinishTransition();
```

### SummaryEdit

The Edit link of the summary: fires OnSummaryEdit and, when allowed, changes to aPage. Next then returns to the summary.

```pascal
function SummaryEdit(aPage: TsgcVCLWizardPage): Boolean;
```

```cpp
bool __fastcall SummaryEdit(TsgcVCLWizardPage * aPage);
```

**Returns:** Boolean

### Next

Moves to the next page that is not skipped, firing OnBeforePageChange and OnPageChanged. On the last page it calls Finish. True when the page changed or the wizard finished.

```pascal
function Next: Boolean;
```

```cpp
bool __fastcall Next();
```

**Returns:** Boolean

### Back

Moves to the previous page that is not skipped, with the same events.

```pascal
function Back: Boolean;
```

```cpp
bool __fastcall Back();
```

**Returns:** Boolean

### GoToPage

Moves to any page that is not skipped, with the same events. False for a skipped page or an index out of range.

```pascal
function GoToPage(aIndex: Integer): Boolean;
```

```cpp
bool __fastcall GoToPage(int aIndex);
```

**Returns:** Boolean

### Finish

Fires OnBeforePageChange with aToIndex = PageCount and, when allowed, OnFinish.

```pascal
function Finish: Boolean;
```

```cpp
bool __fastcall Finish();
```

**Returns:** Boolean

### Cancel

Fires OnCancel.

```pascal
procedure Cancel;
```

```cpp
void __fastcall Cancel();
```

### NextPageIndex

The next or previous page after aIndex that is not skipped, -1 when none.

```pascal
function NextPageIndex(aIndex: Integer): Integer;
```

```cpp
int __fastcall NextPageIndex(int aIndex);
```

**Returns:** Integer

### PrevPageIndex

The next or previous page after aIndex that is not skipped, -1 when none.

```pascal
function PrevPageIndex(aIndex: Integer): Integer;
```

```cpp
int __fastcall PrevPageIndex(int aIndex);
```

**Returns:** Integer

### IsLastPage

True when no page after the active one can be reached, so Next shows Finish.

```pascal
function IsLastPage: Boolean;
```

```cpp
bool __fastcall IsLastPage();
```

**Returns:** Boolean

### IndexOfPage

The index of a page, -1 when it is not a page of this wizard.

```pascal
function IndexOfPage(aPage: TsgcVCLWizardPage): Integer;
```

```cpp
int __fastcall IndexOfPage(TsgcVCLWizardPage * aPage);
```

**Returns:** Integer

### AddPage

Creates a page with that Caption, owned by aOwner (nil uses the owner of the wizard), and places it last.

```pascal
function AddPage(const aCaption: string; aOwner: TComponent = nil): TsgcVCLWizardPage;
```

```cpp
TsgcVCLWizardPage * __fastcall AddPage(const UnicodeString aCaption, TComponent * aOwner = nil);
```

**Returns:** page class

