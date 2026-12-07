# TsgcAvaloniaWizard

namespace: esegece.sgcWizard
assembly: esegece.sgcWizard.Avalonia
host: Avalonia
delphi: TsgcVCLWizard, TsgcFMXWizard (unit sgcWizard_VCL)

Add `using esegece.sgcWizard;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcWizard_VCL

**TsgcVCLWizard** is the VCL wizard, Windows only. Its pages are the TsgcVCLWizardPage child controls, the stepper band shows one step per page and the button bar moves between them. It inherits from TCustomControl and publishes Align, Anchors, Constraints, Enabled, Font, ParentFont, ShowHint, ParentShowHint, TabOrder, TabStop and Visible.

## XAML

Declare the namespace on the root element of the `.axaml` file, then the control:

```xml
xmlns:sgc="https://www.esegece.com/sgcui"

<sgc:TsgcAvaloniaWizard x:Name="AvaloniaWizard1" />
```

Properties listed below can be set as XAML attributes when their type has a
text form (numbers, strings, booleans, enums); the others are set in code.

## Bindable properties

Avalonia properties, the targets of bindings, styles and animations:

| Field | Property type | Owner |
| --- | --- | --- |
| `AccentColorProperty` | `uint` | `TsgcAvaloniaWizard` |
| `ActivePageIndexProperty` | `int` | `TsgcAvaloniaWizard` |
| `BackCaptionProperty` | `string` | `TsgcAvaloniaWizard` |
| `CancelCaptionProperty` | `string` | `TsgcAvaloniaWizard` |
| `FinishCaptionProperty` | `string` | `TsgcAvaloniaWizard` |
| `NextCaptionProperty` | `string` | `TsgcAvaloniaWizard` |
| `ReduceMotionProperty` | `TsgcWizardReduceMotion` | `TsgcAvaloniaWizard` |
| `ShowCancelProperty` | `bool` | `TsgcAvaloniaWizard` |
| `StepperPositionProperty` | `TsgcWizardStepperPosition` | `TsgcAvaloniaWizard` |
| `ThemeProperty` | `TsgcUITheme` | `TsgcAvaloniaWizard` |
| `TransitionDurationProperty` | `int` | `TsgcAvaloniaWizard` |
| `TransitionProperty` | `TsgcWizardTransition` | `TsgcAvaloniaWizard` |

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `uint AccentColor { get; set; }` | `uint` | A $AARRGGBB accent for the active and completed steps, the done connectors and the default button. 0 (default) uses the accent of the theme. |
| `TsgcAvaloniaWizardPage ActivePage { get; set; }` | `TsgcAvaloniaWizardPage` | Public. The visible page, or nil. Setting it switches the page without events. |
| `int ActivePageIndex { get; set; }` | `int` | The index of the visible page. Setting it by code switches the page directly, without events. Default 0. |
| `string BackCaption { get; set; }` | `string` | The captions of the buttons. Defaults Back, Next, Finish and Cancel. They are stored only when changed. See Button captions. |
| `TsgcAvaloniaWizardButtonBar ButtonBar { get; }` | `TsgcAvaloniaWizardButtonBar` | Public, read only. The internal button bar. ButtonCount, Buttons, ButtonRect and ButtonAt describe the buttons as they are drawn. |
| `string CancelCaption { get; set; }` | `string` | The captions of the buttons. Defaults Back, Next, Finish and Cancel. They are stored only when changed. See Button captions. |
| `string FinishCaption { get; set; }` | `string` | The captions of the buttons. Defaults Back, Next, Finish and Cancel. They are stored only when changed. See Button captions. |
| `string NextCaption { get; set; }` | `string` | The captions of the buttons. Defaults Back, Next, Finish and Cancel. They are stored only when changed. See Button captions. |
| `TsgcWizardPageChangeEvent OnBeforePageChange { get; set; }` | [TsgcWizardPageChangeEvent](../types/TsgcWizardPageChangeEvent.md) | Before every change by Next, Back, GoToPage, Finish or a click on a step. aFromIndex, aToIndex and var aAllow: set aAllow to False to stay on the page. aToIndex = PageCount means Finish. See Validation. |
| `TsgcUINotifyEvent OnCancel { get; set; }` | [TsgcUINotifyEvent](../types/TsgcUINotifyEvent.md) | Cancel, the Cancel button or Escape. |
| `TsgcUINotifyEvent OnFinish { get; set; }` | [TsgcUINotifyEvent](../types/TsgcUINotifyEvent.md) | After Finish was allowed. See Finish and Cancel. |
| `TsgcWizardSummaryItemsEvent OnGetSummaryItems { get; set; }` | [TsgcWizardSummaryItemsEvent](../types/TsgcWizardSummaryItemsEvent.md) | Fires for every page of the summary: add, change or delete the lines of aItems. |
| `TsgcUINotifyEvent OnPageChanged { get; set; }` | [TsgcUINotifyEvent](../types/TsgcUINotifyEvent.md) | After the page changed. |
| `TsgcWizardSummaryEditEvent OnSummaryEdit { get; set; }` | [TsgcWizardSummaryEditEvent](../types/TsgcWizardSummaryEditEvent.md) | The Edit link of the page aPage was used. var aAllow False stays on the summary. |
| `TsgcWizardTransitionEvent OnTransitionEnd { get; set; }` | [TsgcWizardTransitionEvent](../types/TsgcWizardTransitionEvent.md) | The transition ended. |
| `TsgcWizardTransitionEvent OnTransitionStart { get; set; }` | [TsgcWizardTransitionEvent](../types/TsgcWizardTransitionEvent.md) | A transition starts, after OnBeforePageChange and before OnPageChanged. aFromIndex and aToIndex are the pages. |
| `int PageCount { get; }` | `int` | Public, read only. The number of pages. |
| `AvaloniaList<TsgcAvaloniaWizardPage> Pages { get; }` | `AvaloniaList<TsgcAvaloniaWizardPage>` | Public, read only. The pages, in control order. |
| `TsgcWizardReduceMotion ReduceMotion { get; set; }` | [TsgcWizardReduceMotion](../types/TsgcWizardReduceMotion.md) | wrmSystem (default) follows the system setting, wrmReduce never animates, wrmAnimate always animates. |
| `bool ReturnToSummary { get; }` | `bool` | Public, read only. True after an Edit link of the summary was used, until the summary is shown again. |
| `bool ShowCancel { get; set; }` | `bool` | Shows the Cancel button. Default True. |
| `bool ShowSummary { get; set; }` | `bool` | Adds a generated read only summary page as the last page. Default False. See Summary page. |
| `TsgcAvaloniaStepper Stepper { get; }` | `TsgcAvaloniaStepper` | Public, read only. The internal stepper band. |
| `TsgcWizardStepperPosition StepperPosition { get; set; }` | [TsgcWizardStepperPosition](../types/TsgcWizardStepperPosition.md) | wspTop (default) shows a horizontal stepper band at the top, wspLeft a vertical band on the left, wspNone hides it. See Stepper layout. |
| `string SummaryCaption { get; set; }` | `string` | The caption of the summary step. Empty uses the localized default. |
| `TsgcAvaloniaWizardSummaryPage SummaryPage { get; }` | `TsgcAvaloniaWizardSummaryPage` | Public, read only. The generated summary page, nil while ShowSummary is False. See TsgcVCLWizardSummary. |
| `string SummaryTitle { get; set; }` | `string` | The heading of the summary page. Empty uses the localized default. |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](../types/TsgcUITheme.md) | utDefault (default, follows the application theme), utLight, utDark or utCustom. The wizard pushes it into the band, the button bar and the child controls of the pages. See Themes. |
| `TsgcWizardTransition Transition { get; set; }` | [TsgcWizardTransition](../types/TsgcWizardTransition.md) | wtNone (default), wtSlide, wtFade or wtSlideFade. The animation of the page changes made by the navigation. See Page transitions. |
| `int TransitionDuration { get; set; }` | `int` | The length of a transition in milliseconds. Default 200. 0 turns the animation off. |
| `bool Transitioning { get; }` | `bool` | Public, read only. True while a transition animates. |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `TsgcAvaloniaWizardPage AddPage(string aCaption)` | `TsgcAvaloniaWizardPage` | Creates a page with that Caption, owned by aOwner (nil uses the owner of the wizard), and places it last. |
| `bool Back()` | `bool` | Moves to the previous page that is not skipped, with the same events. |
| `void Cancel()` | `void` | Fires OnCancel. |
| `bool Finish()` | `bool` | Fires OnBeforePageChange with aToIndex = PageCount and, when allowed, OnFinish. |
| `void FinishTransition()` | `void` | Ends a running transition at once and fires OnTransitionEnd. |
| `TsgcUIAccElement GetAccRoot()` | [TsgcUIAccElement](../types/TsgcUIAccElement.md) | |
| `bool GoToPage(int aIndex)` | `bool` | Moves to any page that is not skipped, with the same events. False for a skipped page or an index out of range. |
| `int IndexOfPage(TsgcAvaloniaWizardPage aPage)` | `int` | The index of a page, -1 when it is not a page of this wizard. |
| `bool IsLastPage()` | `bool` | True when no page after the active one can be reached, so Next shows Finish. |
| `bool Next()` | `bool` | Moves to the next page that is not skipped, firing OnBeforePageChange and OnPageChanged. On the last page it calls Finish. True when the page changed or the wizard finished. |
| `int NextPageIndex(int aIndex)` | `int` | The next or previous page after aIndex that is not skipped, -1 when none. |
| `int PrevPageIndex(int aIndex)` | `int` | The next or previous page after aIndex that is not skipped, -1 when none. |
| `void Render(DrawingContext context)` | `void` | |
| `bool SummaryEdit(TsgcAvaloniaWizardPage aPage)` | `bool` | The Edit link of the summary: fires OnSummaryEdit and, when allowed, changes to aPage. Next then returns to the summary. |

