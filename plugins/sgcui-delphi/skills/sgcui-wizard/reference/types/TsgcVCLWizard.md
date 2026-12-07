# TsgcVCLWizard

kind: class
unit: sgcWizard_VCL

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

| Delphi | Type | Description |
| --- | --- | --- |
| `Transitioning: Boolean (read-only)` | `Boolean` | Public, read only. True while a transition animates. |
| `SummaryPage: TsgcVCLWizardSummaryPage (read-only)` | [TsgcVCLWizardSummaryPage](./TsgcVCLWizardSummaryPage.md) | Public, read only. The generated summary page, nil while ShowSummary is False. See TsgcVCLWizardSummary. |
| `ReturnToSummary: Boolean (read-only)` | `Boolean` | Public, read only. True after an Edit link of the summary was used, until the summary is shown again. |
| `PageCount: Integer (read-only)` | `Integer` | Public, read only. The number of pages. |
| `Pages[Index: Integer]: TsgcVCLWizardPage (read-only)` | [TsgcVCLWizardPage](./TsgcVCLWizardPage.md) | Public, read only. The pages, in control order. |
| `ActivePage: TsgcVCLWizardPage` | [TsgcVCLWizardPage](./TsgcVCLWizardPage.md) | Public. The visible page, or nil. Setting it switches the page without events. |
| `Stepper: TsgcVCLStepper (read-only)` | [TsgcVCLStepper](./TsgcVCLStepper.md) | Public, read only. The internal stepper band. |
| `ButtonBar: TsgcVCLWizardButtonBar (read-only)` | [TsgcVCLWizardButtonBar](./TsgcVCLWizardButtonBar.md) | Public, read only. The internal button bar. ButtonCount, Buttons, ButtonRect and ButtonAt describe the buttons as they are drawn. |
| `ActivePageIndex: Integer` | `Integer` | The index of the visible page. Setting it by code switches the page directly, without events. Default 0. |
| `StepperPosition: TsgcWizardStepperPosition` | [TsgcWizardStepperPosition](./TsgcWizardStepperPosition.md) | wspTop (default) shows a horizontal stepper band at the top, wspLeft a vertical band on the left, wspNone hides it. See Stepper layout. |
| `BackCaption: string` | `string` | The captions of the buttons. Defaults Back, Next, Finish and Cancel. They are stored only when changed. See Button captions. |
| `NextCaption: string` | `string` | The captions of the buttons. Defaults Back, Next, Finish and Cancel. They are stored only when changed. See Button captions. |
| `FinishCaption: string` | `string` | The captions of the buttons. Defaults Back, Next, Finish and Cancel. They are stored only when changed. See Button captions. |
| `CancelCaption: string` | `string` | The captions of the buttons. Defaults Back, Next, Finish and Cancel. They are stored only when changed. See Button captions. |
| `ShowCancel: Boolean` | `Boolean` | Shows the Cancel button. Default True. |
| `HelpCaption: string` | `string` |  |
| `ShowHelp: Boolean` | `Boolean` |  |
| `Watermark: TPicture` | `TPicture` |  |
| `ShowPageHeader: Boolean` | `Boolean` |  |
| `Theme: TsgcUITheme` | [TsgcUITheme](./TsgcUITheme.md) | utDefault (default, follows the application theme), utLight, utDark or utCustom. The wizard pushes it into the band, the button bar and the child controls of the pages. See Themes. |
| `AccentColor: TsgcUIColor` | `TsgcUIColor` | A $AARRGGBB accent for the active and completed steps, the done connectors and the default button. 0 (default) uses the accent of the theme. |
| `AccessibleName: string` | `string` |  |
| `AccessibleDescription: string` | `string` |  |
| `Transition: TsgcWizardTransition` | [TsgcWizardTransition](./TsgcWizardTransition.md) | wtNone (default), wtSlide, wtFade or wtSlideFade. The animation of the page changes made by the navigation. See Page transitions. |
| `TransitionDuration: Integer` | `Integer` | The length of a transition in milliseconds. Default 200. 0 turns the animation off. |
| `ReduceMotion: TsgcWizardReduceMotion` | [TsgcWizardReduceMotion](./TsgcWizardReduceMotion.md) | wrmSystem (default) follows the system setting, wrmReduce never animates, wrmAnimate always animates. |
| `Align` |  |  |
| `Anchors: TAnchors` | `TAnchors` |  |
| `BiDiMode: TBiDiMode` | `TBiDiMode` |  |
| `ParentBiDiMode: Boolean` | `Boolean` |  |
| `Constraints: TSizeConstraints` | `TSizeConstraints` |  |
| `Enabled: Boolean` | `Boolean` |  |
| `Font: TFont` | `TFont` |  |
| `ParentFont: Boolean` | `Boolean` |  |
| `ShowHint: Boolean` | `Boolean` |  |
| `ParentShowHint: Boolean` | `Boolean` |  |
| `TabOrder: TTabOrder` | `TTabOrder` |  |
| `TabStop: Boolean` | `Boolean` |  |
| `Visible: Boolean` | `Boolean` |  |
| `ShowSummary: Boolean` | `Boolean` | Adds a generated read only summary page as the last page. Default False. See Summary page. |
| `SummaryTitle: string` | `string` | The heading of the summary page. Empty uses the localized default. |
| `SummaryCaption: string` | `string` | The caption of the summary step. Empty uses the localized default. |

## Events

| Delphi | Type | Description |
| --- | --- | --- |
| `OnBeforePageChange: TsgcWizardPageChangeEvent` | [TsgcWizardPageChangeEvent](./TsgcWizardPageChangeEvent.md) | Before every change by Next, Back, GoToPage, Finish or a click on a step. aFromIndex, aToIndex and var aAllow: set aAllow to False to stay on the page. aToIndex = PageCount means Finish. See Validation. |
| `OnPageChanged: TNotifyEvent` | `TNotifyEvent` | After the page changed. |
| `OnFinish: TNotifyEvent` | `TNotifyEvent` | After Finish was allowed. See Finish and Cancel. |
| `OnCancel: TNotifyEvent` | `TNotifyEvent` | Cancel, the Cancel button or Escape. |
| `OnHelp: TNotifyEvent` | `TNotifyEvent` |  |
| `OnTransitionStart: TsgcWizardTransitionEvent` | [TsgcWizardTransitionEvent](./TsgcWizardTransitionEvent.md) | A transition starts, after OnBeforePageChange and before OnPageChanged. aFromIndex and aToIndex are the pages. |
| `OnTransitionEnd: TsgcWizardTransitionEvent` | [TsgcWizardTransitionEvent](./TsgcWizardTransitionEvent.md) | The transition ended. |
| `OnGetSummaryItems: TsgcWizardSummaryItemsEvent` | [TsgcWizardSummaryItemsEvent](./TsgcWizardSummaryItemsEvent.md) | Fires for every page of the summary: add, change or delete the lines of aItems. |
| `OnSummaryEdit: TsgcWizardSummaryEditEvent` | [TsgcWizardSummaryEditEvent](./TsgcWizardSummaryEditEvent.md) | The Edit link of the page aPage was used. var aAllow False stays on the summary. |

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

