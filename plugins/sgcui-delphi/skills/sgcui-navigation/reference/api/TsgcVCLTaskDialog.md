# TsgcVCLTaskDialog

unit: sgcNavigation_Dialog_VCL

Add `sgcNavigation_Dialog_VCL` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcNavigation_Dialog_VCL. **Package:** sgcNavigationVCL (runtime), on the **SGC Navigation** palette page. .NET: TsgcWinFormsTaskDialog.

The VCL task dialog, Windows only: a non visual component with the shape of TTaskDialog that shows a themed modal dialog. Set it up in the Object Inspector or in code and call Execute. See Task Dialog for the behaviour in detail, and Message and Input Boxes for the one line helpers of this unit.

The task dialog is in every edition of sgcNavigation, Community included.

The dialog is a real top level window with a dialog border, centred on its owner form with Placement ndlOwnerCenter or on the screen with ndlScreenCenter. Its owner window is the active form, or the window passed to Execute. Its size follows the per monitor DPI of the owner form, again after a DPI change from Delphi 10.3. In a dark theme it gets a dark title bar. The close box follows the cancel rule and is disabled when no cancel applies.

### Keyboard and accessibility

The dialog has the keyboard of the task dialog: Tab, the arrows, Enter, Space, Esc, Ctrl+C, F1 and the access keys. The input fields are TEdit controls with PasswordChar, MaxLength and, from Delphi 2009, TextHint. Narrator reads the title of the window first, then the content of the dialog. See Accessibility.

### Example

A choice with radio buttons that closes with OK after 15 seconds and shows the countdown:

```pascal
uses
  Classes, Controls, Forms,
  sgcNavigation_Dialog, sgcNavigation_Dialog_VCL;

procedure TMainForm.ChooseExport;
begin
  sgcTaskDialog.Caption := 'Export';
  sgcTaskDialog.Title := 'Export the report as';
  sgcTaskDialog.Radios.Clear;
  sgcTaskDialog.Radios.Add.Caption := '&PDF';
  sgcTaskDialog.Radios.Add.Caption := '&Excel';
  sgcTaskDialog.Radios.Add.Caption := '&CSV';
  sgcTaskDialog.DefaultRadio := 0;
  sgcTaskDialog.CommonButtons := [dcbOK, dcbCancel];
  sgcTaskDialog.Timeout := 15000;
  sgcTaskDialog.Options := [dopAllowCancel, dopShowCountdown];
  if sgcTaskDialog.Execute then
    ExportReport(sgcTaskDialog.RadioIndex);
end;
```

```cpp
#include <vcl.h>
#include "sgcNavigation_Dialog.hpp"
#include "sgcNavigation_Dialog_VCL.hpp"

void TMainForm::ChooseExport()
{
  sgcTaskDialog->Caption = "Export";
  sgcTaskDialog->Title = "Export the report as";
  sgcTaskDialog->Radios->Clear();
  sgcTaskDialog->Radios->Add()->Caption = "&PDF";
  sgcTaskDialog->Radios->Add()->Caption = "&Excel";
  sgcTaskDialog->Radios->Add()->Caption = "&CSV";
  sgcTaskDialog->DefaultRadio = 0;
  sgcTaskDialog->CommonButtons = TsgcTaskDialogCommonButtons() << dcbOK
    << dcbCancel;
  sgcTaskDialog->Timeout = 15000;
  sgcTaskDialog->Options = TsgcTaskDialogOptions() << dopAllowCancel
    << dopShowCountdown;
  if (sgcTaskDialog->Execute())
    ExportReport(sgcTaskDialog->RadioIndex);
}
```

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `Controller: TsgcTaskDialogController (read-only)` | [TsgcTaskDialogController](../types/TsgcTaskDialogController.md) | `__property TsgcTaskDialogController * Controller /* read-only */;` | Public, read only. The framework neutral controller and its Model. |
| `ModalResult: Integer (read-only)` | `Integer` | `__property int ModalResult /* read-only */;` | Public. The result as a Controls.mr* value, or the ModalResult of a custom button unchanged. |
| `RadioIndex: Integer (read-only)` | `Integer` | `__property int RadioIndex /* read-only */;` | Public. The chosen radio button and the state of the verification check box. |
| `Verified: Boolean (read-only)` | `Boolean` | `__property bool Verified /* read-only */;` | Public. The chosen radio button and the state of the verification check box. |
| `InputValues[aIndex: Integer]: string (read-only)` | `string` | `__property UnicodeString InputValues[aIndex: Integer] /* read-only */;` | Public. The value of an input field after the dialog closed. |
| `Caption: string` | `string` | `__property UnicodeString Caption;` |  |
| `Title: string` | `string` | `__property UnicodeString Title;` |  |
| `Text: string` | `string` | `__property UnicodeString Text;` |  |
| `Icon: TsgcTaskDialogIcon` | [TsgcTaskDialogIcon](../types/TsgcTaskDialogIcon.md) | `__property TsgcTaskDialogIcon Icon;` |  |
| `CommonButtons: TsgcTaskDialogCommonButtons` | `TsgcTaskDialogCommonButtons` | `__property TsgcTaskDialogCommonButtons CommonButtons;` |  |
| `DefaultButton: TsgcTaskDialogCommonButton` | [TsgcTaskDialogCommonButton](../types/TsgcTaskDialogCommonButton.md) | `__property TsgcTaskDialogCommonButton DefaultButton;` |  |
| `CancelButton: TsgcTaskDialogCommonButton` | [TsgcTaskDialogCommonButton](../types/TsgcTaskDialogCommonButton.md) | `__property TsgcTaskDialogCommonButton CancelButton;` |  |
| `Buttons: TsgcTaskDialogButtons` | [TsgcTaskDialogButtons](../types/TsgcTaskDialogButtons.md) | `__property TsgcTaskDialogButtons * Buttons;` |  |
| `Radios: TsgcTaskDialogRadios` | [TsgcTaskDialogRadios](../types/TsgcTaskDialogRadios.md) | `__property TsgcTaskDialogRadios * Radios;` |  |
| `DefaultRadio: Integer` | `Integer` | `__property int DefaultRadio;` |  |
| `Inputs: TsgcTaskDialogInputs` | [TsgcTaskDialogInputs](../types/TsgcTaskDialogInputs.md) | `__property TsgcTaskDialogInputs * Inputs;` |  |
| `VerificationText: string` | `string` | `__property UnicodeString VerificationText;` |  |
| `VerificationChecked: Boolean` | `Boolean` | `__property bool VerificationChecked;` |  |
| `ExpandedText: string` | `string` | `__property UnicodeString ExpandedText;` |  |
| `ExpandButtonCaption: string` | `string` | `__property UnicodeString ExpandButtonCaption;` |  |
| `CollapseButtonCaption: string` | `string` | `__property UnicodeString CollapseButtonCaption;` |  |
| `Expanded: Boolean` | `Boolean` | `__property bool Expanded;` |  |
| `FooterText: string` | `string` | `__property UnicodeString FooterText;` |  |
| `FooterIcon: TsgcTaskDialogIcon` | [TsgcTaskDialogIcon](../types/TsgcTaskDialogIcon.md) | `__property TsgcTaskDialogIcon FooterIcon;` |  |
| `ShowProgress: Boolean` | `Boolean` | `__property bool ShowProgress;` |  |
| `ProgressMin: Integer` | `Integer` | `__property int ProgressMin;` |  |
| `ProgressMax: Integer` | `Integer` | `__property int ProgressMax;` |  |
| `ProgressPosition: Integer` | `Integer` | `__property int ProgressPosition;` |  |
| `ProgressState: TsgcTaskDialogProgressState` | [TsgcTaskDialogProgressState](../types/TsgcTaskDialogProgressState.md) | `__property TsgcTaskDialogProgressState ProgressState;` |  |
| `Timeout: Integer` | `Integer` | `__property int Timeout;` |  |
| `Options: TsgcTaskDialogOptions` | `TsgcTaskDialogOptions` | `__property TsgcTaskDialogOptions Options;` |  |
| `Width: Integer` | `Integer` | `__property int Width;` |  |
| `Placement: TsgcTaskDialogPlacement` | [TsgcTaskDialogPlacement](../types/TsgcTaskDialogPlacement.md) | `__property TsgcTaskDialogPlacement Placement;` |  |
| `HelpContext: Integer` | `Integer` | `__property int HelpContext;` |  |
| `Theme: TsgcUITheme` | [TsgcUITheme](../types/TsgcUITheme.md) | `__property TsgcUITheme Theme;` | utDefault (default) follows the application theme and preset. |
| `BiDiMode: TBiDiMode` | `TBiDiMode` | `__property TBiDiMode BiDiMode;` | The direction. With ParentBiDiMode True (the default) the dialog takes the BiDiMode of its owner form. |
| `ParentBiDiMode: Boolean` | `Boolean` | `__property bool ParentBiDiMode;` | The direction. With ParentBiDiMode True (the default) the dialog takes the BiDiMode of its owner form. |

## Events

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `OnButtonClicked: TsgcTaskDialogButtonEvent` | [TsgcTaskDialogButtonEvent](../types/TsgcTaskDialogButtonEvent.md) | `__property TsgcTaskDialogButtonEvent OnButtonClicked;` | TsgcTaskDialogButtonEvent(Sender, aModalResult, var aCanClose). A button or a command link was clicked. Set aCanClose to False to keep the dialog open. |
| `OnRadioClicked: TsgcTaskDialogIndexEvent` | [TsgcTaskDialogIndexEvent](../types/TsgcTaskDialogIndexEvent.md) | `__property TsgcTaskDialogIndexEvent OnRadioClicked;` | TsgcTaskDialogIndexEvent(Sender, aIndex). A radio button was selected. |
| `OnVerificationClicked: TsgcTaskDialogCheckEvent` | [TsgcTaskDialogCheckEvent](../types/TsgcTaskDialogCheckEvent.md) | `__property TsgcTaskDialogCheckEvent OnVerificationClicked;` | TsgcTaskDialogCheckEvent(Sender, aChecked). The verification check box changed. |
| `OnExpanded: TsgcTaskDialogCheckEvent` | [TsgcTaskDialogCheckEvent](../types/TsgcTaskDialogCheckEvent.md) | `__property TsgcTaskDialogCheckEvent OnExpanded;` | TsgcTaskDialogCheckEvent(Sender, aChecked). The details were shown or hidden. |
| `OnHelp: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnHelp;` | TNotifyEvent. F1 or the Help button. Application.HelpContext(HelpContext) runs too. |
| `OnClose: TsgcTaskDialogCloseEvent` | [TsgcTaskDialogCloseEvent](../types/TsgcTaskDialogCloseEvent.md) | `__property TsgcTaskDialogCloseEvent OnClose;` | TsgcTaskDialogCloseEvent(Sender, aModalResult, aReason). The dialog closed, with ndrButton, ndrCancel, ndrTimeout or ndrCode. |

## Methods

Delphi

```pascal
function Execute: Boolean;
function Execute(aParentWnd: HWND): Boolean;
procedure ClickButton(aModalResult: Integer);
function HostModalResult(aValue: Integer): Integer;
function ControllerModalResult(aValue: Integer): Integer;
```

C++Builder

```cpp
bool __fastcall Execute();
bool __fastcall Execute(HWND aParentWnd);
void __fastcall ClickButton(int aModalResult);
int __fastcall HostModalResult(int aValue);
int __fastcall ControllerModalResult(int aValue);
```

| Methods | Description |
| --- | --- |
| `Execute` | Shows the dialog modally. Returns True when a button other than the cancel button closed it. |
| `ClickButton` | Clicks a button of the shown dialog, for example from a timer or a test. |
| `HostModalResult` | Convert a CS_NAVIGATION_MR_* value to the Controls.mr* value and back. |
| `ControllerModalResult` | Convert a CS_NAVIGATION_MR_* value to the Controls.mr* value and back. |

## Method details

### Execute

Shows the dialog modally. Returns True when a button other than the cancel button closed it.

```pascal
function Execute: Boolean;
function Execute(aParentWnd: HWND): Boolean;
```

```cpp
bool __fastcall Execute();
bool __fastcall Execute(HWND aParentWnd);
```

### ClickButton

Clicks a button of the shown dialog, for example from a timer or a test.

```pascal
procedure ClickButton(aModalResult: Integer);
```

```cpp
void __fastcall ClickButton(int aModalResult);
```

### HostModalResult

Convert a CS_NAVIGATION_MR_* value to the Controls.mr* value and back.

```pascal
function HostModalResult(aValue: Integer): Integer;
```

```cpp
int __fastcall HostModalResult(int aValue);
```

### ControllerModalResult

Convert a CS_NAVIGATION_MR_* value to the Controls.mr* value and back.

```pascal
function ControllerModalResult(aValue: Integer): Integer;
```

```cpp
int __fastcall ControllerModalResult(int aValue);
```

