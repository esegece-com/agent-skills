# TsgcTaskDialogModel

namespace: esegece.sgcNavigation
assembly: esegece.sgcNavigation

## Overview

**Unit:** sgcNavigation_Dialog. **Package:** sgcNavigation (runtime). .NET: TsgcTaskDialogModel.

The task dialog model is the definition of a task dialog: its texts, icon, buttons, radio buttons, input fields, details, verification check box, footer, progress bar and timeout. It is framework neutral and draws nothing. TsgcVCLTaskDialog and TsgcFMXTaskDialog publish its properties, and TsgcTaskDialogController, which owns the model, holds the keyboard, the mouse, the default and cancel rules, the countdown and the result. The unit builds on every platform, Linux64 included.

Every setter raises OnChange, so a change of a shown dialog repaints it, and lays it out again when its height changes.

### Collection items

| Item | Properties |
| --- | --- |
| TsgcTaskDialogButtonItem | Caption (with an & access key), Note (the second line of a command link), ModalResult (0 gives 100 plus the index), Enabled, Default, Cancel and ElevationRequired (a shield glyph). ResultValue returns the value the button closes with. |
| TsgcTaskDialogRadioItem | Caption and Enabled. |
| TsgcTaskDialogInputItem | Prompt, Value, Placeholder, Password and MaxLength (0 for no limit). |

Each collection has Add, which returns the new item, and the default property Items[Index].

### TsgcTaskDialogController

The controller owns a model in Model and talks to its host through IsgcTaskDialogHost. The components create it for you and show it in their Controller property.

| Member | Description |
| --- | --- |
| ClickButton(aModalResult), ClickRadio(aIndex), ToggleVerification, ToggleExpanded | Act as the user does, also from tests. |
| Cancel | Applies the cancel rule. Returns False when no cancel applies. |
| Close(aModalResult, aReason) | Closes the dialog. aReason is ndrCode by default. |
| CopyText, WindowCaption | The text of Ctrl+C and the window title. Both work without a host. |
| ModalResult, CloseReason, RadioIndex, Verified, Expanded, Remaining, Showing, Closed | The state: the result in CS_NAVIGATION_MR_* values, the reason, the chosen radio button, the check box, the details, the milliseconds left (-1 for no countdown), and whether the dialog shows or closed. |
| OnButtonClicked, OnRadioClicked, OnVerificationClicked, OnExpanded, OnHelp, OnClose | The events that the components forward. |

The results use CS_NAVIGATION_MR_NONE 0, OK 1, CANCEL 2, ABORT 3, RETRY 4, IGNORE 5, YES 6, NO 7, CLOSE 8, HELP 9, ALL 12, NOTOALL 13 and YESTOALL 14, the numbers of System.UITypes, and CS_NAVIGATION_MR_CUSTOM (100) plus the index for a custom button without ModalResult. The components convert them to the values of their framework.

GsgcTaskDialogShowHook is a test aid: a procedure(aController) that the hosts call once a dialog is visible, so a test can click a button with ClickButton and the modal call returns. It is nil by default.

### Routines

| Routine | Description |
| --- | --- |
| sgcNavigationDialogButtonCaption(aButton), sgcNavigationDialogButtonResult(aButton) | The translated caption, with its & marker, and the result of a common button. |
| sgcNavigationDialogIconName(aIcon) | The accessible name of an icon, empty for dicNone and dicShield. |
| sgcNavigationDialogStripAccel(aCaption, out aKey) | The caption without &, and its access key character. |
| sgcNavigationDialogSaveToPNG, sgcNavigationDialogSaveToSVG(aController, aStream or aFileName, aTheme, aScale = 1, aRightToLeft = False) | Unit sgcNavigation_Dialog_Render. Writes the dialog card as a PNG or SVG with no window. See Headless rendering. |
| sgcNavigationDialogMeasure, sgcNavigationDialogRender, sgcNavigationDialogHitTest, sgcNavigationDialogRenderIcon | Unit sgcNavigation_Dialog_Render. Lay out, paint and hit test the card on any sgcUICore canvas, for your own hosts. |

### .NET

TsgcTaskDialogModel, TsgcTaskDialogController (IDisposable, with the static ShowHook) and IsgcTaskDialogHost have the same members in the esegece.sgcNavigation namespace. The sets are [Flags] enums, Buttons.Add(aCaption, aModalResult) adds a button in one call, and the indexed Buttons[i] of the controller is the method Buttons(i). The constants are in the static class sgcNavigation_Dialog and the PNG output in sgcNavigation_Dialog_Rendering. See .NET Classes. FontSize (double, default 14, clamped to 6..48) has the same derived sizes. The static property TsgcTaskDialogController.DefaultFontSize is the FontSize every new dialog starts with, the dialogs of the static helpers included.

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `TsgcTaskDialogButtons Buttons { get; }` | [TsgcTaskDialogButtons](TsgcTaskDialogButtons.md) | The custom buttons, or the command links with dopCommandLinks. |
| `TsgcTaskDialogCommonButton CancelButton { get; set; }` | [TsgcTaskDialogCommonButton](TsgcTaskDialogCommonButton.md) | The common button of Esc and of the close box, dcbCancel by default. A custom button with Cancel True wins. |
| `string Caption { get; set; }` | `string` | The window title. Empty takes the name of the icon, else the application title. |
| `string CollapseButtonCaption { get; set; }` | `string` | The captions of the details toggle. Empty uses Show details and Hide details. |
| `TsgcTaskDialogCommonButtons CommonButtons { get; set; }` | [TsgcTaskDialogCommonButtons](TsgcTaskDialogCommonButtons.md) | A set of dcbOK, dcbYes, dcbNo, dcbAbort, dcbRetry, dcbIgnore, dcbAll, dcbNoToAll, dcbYesToAll, dcbCancel, dcbClose and dcbHelp. [dcbOK] by default. |
| `TsgcTaskDialogCommonButton DefaultButton { get; set; }` | [TsgcTaskDialogCommonButton](TsgcTaskDialogCommonButton.md) | The default common button, dcbOK by default. A custom button with Default True wins. |
| `int DefaultRadio { get; set; }` | `int` | The radio button selected when the dialog shows, 0 by default. Out of range selects the first one. Ignored with dopNoDefaultRadio. |
| `string ExpandButtonCaption { get; set; }` | `string` | The captions of the details toggle. Empty uses Show details and Hide details. |
| `bool Expanded { get; set; }` | `bool` | The details show when the dialog opens. False by default. |
| `string ExpandedText { get; set; }` | `string` | The details. Empty shows no details toggle. |
| `TsgcTaskDialogIcon FooterIcon { get; set; }` | [TsgcTaskDialogIcon](TsgcTaskDialogIcon.md) | The footer and its small icon. |
| `string FooterText { get; set; }` | `string` | The footer and its small icon. |
| `int HelpContext { get; set; }` | `int` | The help topic of dcbHelp and F1. |
| `TsgcTaskDialogIcon Icon { get; set; }` | [TsgcTaskDialogIcon](TsgcTaskDialogIcon.md) | dicNone (default), dicInformation, dicWarning, dicError, dicQuestion, dicSuccess or dicShield. |
| `TsgcTaskDialogInputs Inputs { get; }` | [TsgcTaskDialogInputs](TsgcTaskDialogInputs.md) | The input fields. |
| `TsgcUINotifyEvent OnChange { get; set; }` | [TsgcUINotifyEvent](TsgcUINotifyEvent.md) | TNotifyEvent. A property changed. |
| `TsgcTaskDialogOptions Options { get; set; }` | [TsgcTaskDialogOptions](TsgcTaskDialogOptions.md) | dopAllowCancel (Esc closes with Cancel when no cancel button is shown), dopCommandLinks, dopExpandFooterArea (the details show in the footer area), dopNoDefaultRadio and dopShowCountdown. [dopAllowCancel] by default. |
| `TsgcTaskDialogPlacement Placement { get; set; }` | [TsgcTaskDialogPlacement](TsgcTaskDialogPlacement.md) | ndlOwnerCenter (default) or ndlScreenCenter. |
| `int ProgressMax { get; set; }` | `int` | The range, 0 to 100 by default, and the position. |
| `int ProgressMin { get; set; }` | `int` | The range, 0 to 100 by default, and the position. |
| `int ProgressPosition { get; set; }` | `int` | The range, 0 to 100 by default, and the position. |
| `TsgcTaskDialogProgressState ProgressState { get; set; }` | [TsgcTaskDialogProgressState](TsgcTaskDialogProgressState.md) | ndsNormal (default), ndsPaused, ndsError or ndsMarquee. |
| `TsgcTaskDialogRadios Radios { get; }` | [TsgcTaskDialogRadios](TsgcTaskDialogRadios.md) | The radio buttons. |
| `bool ShowProgress { get; set; }` | `bool` | Shows the progress bar. False by default. |
| `string Text { get; set; }` | `string` | The content under the main instruction. |
| `int Timeout { get; set; }` | `int` | Milliseconds before the dialog closes with the default button, 0 (default) for none. |
| `string Title { get; set; }` | `string` | The main instruction. |
| `bool VerificationChecked { get; set; }` | `bool` | The caption and the initial state of the verification check box. Empty shows no check box. |
| `string VerificationText { get; set; }` | `string` | The caption and the initial state of the verification check box. Empty shows no check box. |
| `int Width { get; set; }` | `int` | The width in logical pixels, 440 by default and 320 at least. |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `void Assign(TsgcTaskDialogModel aSource)` | `void` | Copies another model. |
| `bool HasCommonButton(TsgcTaskDialogCommonButton aButton)` | `bool` | |
| `bool HasOption(TsgcTaskDialogOption aOption)` | `bool` | |
| `void SetupMessage(string aText, string aCaption, TsgcTaskDialogIcon aIcon, TsgcTaskDialogCommonButtons aButtons, TsgcTaskDialogCommonButton aDefault)` | `void` | Sets up a message box in one call and clears the custom parts. |

