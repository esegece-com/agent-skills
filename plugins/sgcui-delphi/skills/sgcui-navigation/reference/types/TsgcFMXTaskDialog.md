# TsgcFMXTaskDialog

kind: class
unit: sgcNavigation_Dialog_FMX

## Overview

**Unit:** sgcNavigation_Dialog_FMX. **Package:** sgcNavigationFMX (runtime), on the **SGC Navigation** palette page. .NET: TsgcWpfTaskDialog and TsgcAvaloniaTaskDialog.

The FireMonkey task dialog: a non visual component with the same published properties and events as TsgcVCLTaskDialog. It shows the dialog as an overlay inside the owner form that dims the form and blocks its input, on Windows, macOS, Linux, Android and iOS. See Task Dialog for the behaviour in detail.

The task dialog is in every edition of sgcNavigation, Community included.

The owner form is Screen.ActiveForm, else Application.MainForm. Both Placement values centre the card in the form. The input fields are TEdit controls with Password, MaxLength and TextPrompt. Ctrl+C copies the text through IFMXClipboardService. The Android back key closes the dialog with the cancel rule. FireMonkey has no help system, so F1 and the Help button only raise OnHelp.

**Events**

OnButtonClicked, OnRadioClicked, OnVerificationClicked, OnExpanded, OnHelp and OnClose, as TsgcVCLTaskDialog.

### Example

A confirmation that works on every platform:

```pascal
uses
  System.Classes, System.UITypes, FMX.Forms,
  sgcNavigation_Dialog, sgcNavigation_Dialog_FMX;

procedure TMainForm.btnSignOutClick(Sender: TObject);
begin
  sgcTaskDialog.Title := 'Sign out?';
  sgcTaskDialog.Text := 'The documents that are not synchronized stay on this device.';
  sgcTaskDialog.Icon := dicQuestion;
  sgcTaskDialog.CommonButtons := [dcbYes, dcbNo];
  sgcTaskDialog.DefaultButton := dcbNo;
  sgcTaskDialog.Show(
    procedure(const aModalResult: Integer)
    begin
      if aModalResult = mrYes then
        SignOut;
    end);
end;
```

## Properties

| Delphi | Type | Description |
| --- | --- | --- |
| `Controller: TsgcTaskDialogController (read-only)` | `TsgcTaskDialogController` | Public, read only. The controller, its model and the overlay while the dialog shows. |
| `Model: TsgcTaskDialogModel (read-only)` | `TsgcTaskDialogModel` | Public, read only. The controller, its model and the overlay while the dialog shows. |
| `Overlay: TsgcFMXTaskDialogOverlay (read-only)` | `TsgcFMXTaskDialogOverlay` | Public, read only. The controller, its model and the overlay while the dialog shows. |
| `ModalResult: Integer (read-only)` | `Integer` | Public. The result as a System.UITypes.mr* value, the chosen radio button, the check box and the values of the input fields. |
| `RadioIndex: Integer (read-only)` | `Integer` | Public. The result as a System.UITypes.mr* value, the chosen radio button, the check box and the values of the input fields. |
| `Verified: Boolean (read-only)` | `Boolean` | Public. The result as a System.UITypes.mr* value, the chosen radio button, the check box and the values of the input fields. |
| `InputValues[aIndex: Integer]: string (read-only)` | `string` | Public. The result as a System.UITypes.mr* value, the chosen radio button, the check box and the values of the input fields. |
| `Caption: string` | `string` |  |
| `Title: string` | `string` |  |
| `Text: string` | `string` |  |
| `Icon: TsgcTaskDialogIcon` | `TsgcTaskDialogIcon` |  |
| `CommonButtons: TsgcTaskDialogCommonButtons` | `TsgcTaskDialogCommonButtons` |  |
| `DefaultButton: TsgcTaskDialogCommonButton` | `TsgcTaskDialogCommonButton` |  |
| `CancelButton: TsgcTaskDialogCommonButton` | `TsgcTaskDialogCommonButton` |  |
| `Buttons: TsgcTaskDialogButtons` | `TsgcTaskDialogButtons` |  |
| `Radios: TsgcTaskDialogRadios` | `TsgcTaskDialogRadios` |  |
| `DefaultRadio: Integer` | `Integer` |  |
| `Inputs: TsgcTaskDialogInputs` | `TsgcTaskDialogInputs` |  |
| `VerificationText: string` | `string` |  |
| `VerificationChecked: Boolean` | `Boolean` |  |
| `ExpandedText: string` | `string` |  |
| `ExpandButtonCaption: string` | `string` |  |
| `CollapseButtonCaption: string` | `string` |  |
| `Expanded: Boolean` | `Boolean` |  |
| `FooterText: string` | `string` |  |
| `FooterIcon: TsgcTaskDialogIcon` | `TsgcTaskDialogIcon` |  |
| `ShowProgress: Boolean` | `Boolean` |  |
| `ProgressMin: Integer` | `Integer` |  |
| `ProgressMax: Integer` | `Integer` |  |
| `ProgressPosition: Integer` | `Integer` |  |
| `ProgressState: TsgcTaskDialogProgressState` | `TsgcTaskDialogProgressState` |  |
| `Timeout: Integer` | `Integer` |  |
| `Options: TsgcTaskDialogOptions` | `TsgcTaskDialogOptions` |  |
| `Width: Integer` | `Integer` |  |
| `Placement: TsgcTaskDialogPlacement` | `TsgcTaskDialogPlacement` |  |
| `HelpContext: Integer` | `Integer` |  |
| `Theme: TsgcUITheme` | `TsgcUITheme` | utDefault (default) follows the application theme and preset. |
| `BiDiMode: TBiDiMode` | `TBiDiMode` | The direction. With ParentBiDiMode True (the default) the dialog takes the resolved direction of its form. |
| `ParentBiDiMode: Boolean` | `Boolean` | The direction. With ParentBiDiMode True (the default) the dialog takes the resolved direction of its form. |

## Events

| Delphi | Type | Description |
| --- | --- | --- |
| `OnButtonClicked: TsgcTaskDialogButtonEvent` | `TsgcTaskDialogButtonEvent` | TsgcTaskDialogButtonEvent(Sender, aModalResult, var aCanClose). A button or a command link was clicked. Set aCanClose to False to keep the dialog open. |
| `OnRadioClicked: TsgcTaskDialogIndexEvent` | `TsgcTaskDialogIndexEvent` | TsgcTaskDialogIndexEvent(Sender, aIndex). A radio button was selected. |
| `OnVerificationClicked: TsgcTaskDialogCheckEvent` | `TsgcTaskDialogCheckEvent` | TsgcTaskDialogCheckEvent(Sender, aChecked). The verification check box changed. |
| `OnExpanded: TsgcTaskDialogCheckEvent` | `TsgcTaskDialogCheckEvent` | TsgcTaskDialogCheckEvent(Sender, aChecked). The details were shown or hidden. |
| `OnHelp: TNotifyEvent` | `TNotifyEvent` | TNotifyEvent. F1 or the Help button. Application.HelpContext(HelpContext) runs too. |
| `OnClose: TsgcTaskDialogCloseEvent` | `TsgcTaskDialogCloseEvent` | TsgcTaskDialogCloseEvent(Sender, aModalResult, aReason). The dialog closed, with ndrButton, ndrCancel, ndrTimeout or ndrCode. |

## Methods

```pascal
procedure Show(aOnClose: TsgcTaskDialogCloseEvent = nil);
procedure Show(const aOnClose: TsgcTaskDialogCloseProc);
function Execute: Boolean;
function IsShowing: Boolean;
procedure ClickButton(aModalResult: Integer);
```

| Methods | Description |
| --- | --- |
| `Show` | Shows the dialog and returns at once, on every platform. aOnClose is a TsgcTaskDialogCloseEvent, nil by default, or a TsgcTaskDialogCloseProc, procedure(const aModalResult: Integer). |
| `Execute` | Shows the dialog and waits for the result on Windows, macOS and Linux. Returns True when a button other than the cancel button closed it. Raises EsgcTaskDialogError on Android and iOS. |
| `IsShowing` | True while the dialog shows. |
| `ClickButton` | Clicks a button of the shown dialog. |

## Method details

### Show

Shows the dialog and returns at once, on every platform. aOnClose is a TsgcTaskDialogCloseEvent, nil by default, or a TsgcTaskDialogCloseProc, procedure(const aModalResult: Integer).

```pascal
procedure Show(aOnClose: TsgcTaskDialogCloseEvent = nil);
procedure Show(const aOnClose: TsgcTaskDialogCloseProc);
```

```cpp
void __fastcall Show(TsgcTaskDialogCloseEvent aOnClose = nil);
void __fastcall Show(const TsgcTaskDialogCloseProc aOnClose);
```

### Execute

Shows the dialog and waits for the result on Windows, macOS and Linux. Returns True when a button other than the cancel button closed it. Raises EsgcTaskDialogError on Android and iOS.

```pascal
function Execute: Boolean;
```

```cpp
bool __fastcall Execute();
```

### IsShowing

True while the dialog shows.

```pascal
function IsShowing: Boolean;
```

```cpp
bool __fastcall IsShowing();
```

### ClickButton

Clicks a button of the shown dialog.

```pascal
procedure ClickButton(aModalResult: Integer);
```

```cpp
void __fastcall ClickButton(int aModalResult);
```

