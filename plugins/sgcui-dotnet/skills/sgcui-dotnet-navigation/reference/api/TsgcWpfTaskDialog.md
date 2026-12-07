# TsgcWpfTaskDialog

namespace: esegece.sgcNavigation
assembly: esegece.sgcNavigation.Wpf
host: Wpf
delphi: TsgcVCLTaskDialog, TsgcFMXTaskDialog (unit sgcNavigation_Dialog_VCL)

Add `using esegece.sgcNavigation;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcNavigation_Dialog_VCL. **Package:** sgcNavigationVCL (runtime), on the **SGC Navigation** palette page. .NET: TsgcWinFormsTaskDialog.

The VCL task dialog, Windows only: a non visual component with the shape of TTaskDialog that shows a themed modal dialog. Set it up in the Object Inspector or in code and call Execute. See Task Dialog for the behaviour in detail, and Message and Input Boxes for the one line helpers of this unit.

The task dialog is in every edition of sgcNavigation, Community included.

The dialog is a real top level window with a dialog border, centred on its owner form with Placement ndlOwnerCenter or on the screen with ndlScreenCenter. Its owner window is the active form, or the window passed to Execute. Its size follows the per monitor DPI of the owner form, again after a DPI change from Delphi 10.3. In a dark theme it gets a dark title bar. The close box follows the cancel rule and is disabled when no cancel applies.

### Keyboard and accessibility

The dialog has the keyboard of the task dialog: Tab, the arrows, Enter, Space, Esc, Ctrl+C, F1 and the access keys. The input fields are TEdit controls with PasswordChar, MaxLength and, from Delphi 2009, TextHint. Narrator reads the title of the window first, then the content of the dialog. See Accessibility.

### .NET

The WinForms class is **TsgcWinFormsTaskDialog** in the esegece.sgcNavigation namespace, with the model properties, Theme, RightToLeft, ShowDialog, Execute and ShowAsync. Buttons, Radios and Inputs are filled in code, the designer does not serialize them. See .NET Classes. FontSize (double, default 14, clamped to 6..48) has the same derived sizes. The static property TsgcTaskDialogController.DefaultFontSize is the FontSize every new dialog starts with, the dialogs of the static helpers included.

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `TsgcTaskDialogButtons Buttons { get; }` | [TsgcTaskDialogButtons](../types/TsgcTaskDialogButtons.md) | |
| `TsgcTaskDialogCommonButton CancelButton { get; set; }` | [TsgcTaskDialogCommonButton](../types/TsgcTaskDialogCommonButton.md) | |
| `string Caption { get; set; }` | `string` | |
| `string CollapseButtonCaption { get; set; }` | `string` | |
| `TsgcTaskDialogCommonButtons CommonButtons { get; set; }` | [TsgcTaskDialogCommonButtons](../types/TsgcTaskDialogCommonButtons.md) | |
| `TsgcTaskDialogController Controller { get; }` | [TsgcTaskDialogController](../types/TsgcTaskDialogController.md) | Public, read only. The framework neutral controller and its Model. |
| `TsgcTaskDialogCommonButton DefaultButton { get; set; }` | [TsgcTaskDialogCommonButton](../types/TsgcTaskDialogCommonButton.md) | |
| `int DefaultRadio { get; set; }` | `int` | |
| `TsgcWpfTaskDialogWindow DialogWindow { get; }` | `TsgcWpfTaskDialogWindow` | |
| `string ExpandButtonCaption { get; set; }` | `string` | |
| `bool Expanded { get; set; }` | `bool` | |
| `string ExpandedText { get; set; }` | `string` | |
| `FlowDirection FlowDirection { get; set; }` | `FlowDirection` | |
| `TsgcTaskDialogIcon FooterIcon { get; set; }` | [TsgcTaskDialogIcon](../types/TsgcTaskDialogIcon.md) | |
| `string FooterText { get; set; }` | `string` | |
| `int HelpContext { get; set; }` | `int` | |
| `TsgcTaskDialogIcon Icon { get; set; }` | [TsgcTaskDialogIcon](../types/TsgcTaskDialogIcon.md) | |
| `TsgcTaskDialogInputs Inputs { get; }` | [TsgcTaskDialogInputs](../types/TsgcTaskDialogInputs.md) | |
| `bool IsShowing { get; }` | `bool` | |
| `int ModalResult { get; }` | `int` | Public. The result as a Controls.mr* value, or the ModalResult of a custom button unchanged. |
| `TsgcTaskDialogModel Model { get; }` | [TsgcTaskDialogModel](../types/TsgcTaskDialogModel.md) | |
| `TsgcTaskDialogButtonEvent OnButtonClicked { get; set; }` | [TsgcTaskDialogButtonEvent](../types/TsgcTaskDialogButtonEvent.md) | TsgcTaskDialogButtonEvent(Sender, aModalResult, var aCanClose). A button or a command link was clicked. Set aCanClose to False to keep the dialog open. |
| `TsgcTaskDialogCloseEvent OnClose { get; set; }` | [TsgcTaskDialogCloseEvent](../types/TsgcTaskDialogCloseEvent.md) | TsgcTaskDialogCloseEvent(Sender, aModalResult, aReason). The dialog closed, with ndrButton, ndrCancel, ndrTimeout or ndrCode. |
| `TsgcTaskDialogCheckEvent OnExpanded { get; set; }` | [TsgcTaskDialogCheckEvent](../types/TsgcTaskDialogCheckEvent.md) | TsgcTaskDialogCheckEvent(Sender, aChecked). The details were shown or hidden. |
| `TsgcUINotifyEvent OnHelp { get; set; }` | [TsgcUINotifyEvent](../types/TsgcUINotifyEvent.md) | TNotifyEvent. F1 or the Help button. Application.HelpContext(HelpContext) runs too. |
| `TsgcTaskDialogIndexEvent OnRadioClicked { get; set; }` | [TsgcTaskDialogIndexEvent](../types/TsgcTaskDialogIndexEvent.md) | TsgcTaskDialogIndexEvent(Sender, aIndex). A radio button was selected. |
| `TsgcTaskDialogCheckEvent OnVerificationClicked { get; set; }` | [TsgcTaskDialogCheckEvent](../types/TsgcTaskDialogCheckEvent.md) | TsgcTaskDialogCheckEvent(Sender, aChecked). The verification check box changed. |
| `TsgcTaskDialogOptions Options { get; set; }` | [TsgcTaskDialogOptions](../types/TsgcTaskDialogOptions.md) | |
| `TsgcTaskDialogPlacement Placement { get; set; }` | [TsgcTaskDialogPlacement](../types/TsgcTaskDialogPlacement.md) | |
| `int ProgressMax { get; set; }` | `int` | |
| `int ProgressMin { get; set; }` | `int` | |
| `int ProgressPosition { get; set; }` | `int` | |
| `TsgcTaskDialogProgressState ProgressState { get; set; }` | [TsgcTaskDialogProgressState](../types/TsgcTaskDialogProgressState.md) | |
| `int RadioIndex { get; }` | `int` | Public. The chosen radio button and the state of the verification check box. |
| `TsgcTaskDialogRadios Radios { get; }` | [TsgcTaskDialogRadios](../types/TsgcTaskDialogRadios.md) | |
| `bool ShowProgress { get; set; }` | `bool` | |
| `string Text { get; set; }` | `string` | |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](../types/TsgcUITheme.md) | utDefault (default) follows the application theme and preset. |
| `int Timeout { get; set; }` | `int` | |
| `string Title { get; set; }` | `string` | |
| `bool VerificationChecked { get; set; }` | `bool` | |
| `string VerificationText { get; set; }` | `string` | |
| `bool Verified { get; }` | `bool` | Public. The chosen radio button and the state of the verification check box. |
| `int Width { get; set; }` | `int` | |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `void ClickButton(int aModalResult)` | `void` | Clicks a button of the shown dialog, for example from a timer or a test. |
| `int Execute(Window owner)` | `int` | Shows the dialog modally. Returns True when a button other than the cancel button closed it. |
| `string InputValues(int aIndex)` | `string` | Public. The value of an input field after the dialog closed. |
| `Task<int> ShowAsync(Window owner)` | `Task<int>` | |
| `bool? ShowDialog(Window owner)` | `bool?` | |

