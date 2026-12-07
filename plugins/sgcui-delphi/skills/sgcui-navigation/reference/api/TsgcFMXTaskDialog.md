# TsgcFMXTaskDialog

unit: sgcNavigation_Dialog_FMX

Add `sgcNavigation_Dialog_FMX` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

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

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `Controller: TsgcTaskDialogController (read-only)` | [TsgcTaskDialogController](../types/TsgcTaskDialogController.md) | `__property TsgcTaskDialogController * Controller /* read-only */;` | Public, read only. The controller, its model and the overlay while the dialog shows. |
| `Model: TsgcTaskDialogModel (read-only)` | [TsgcTaskDialogModel](../types/TsgcTaskDialogModel.md) | `__property TsgcTaskDialogModel * Model /* read-only */;` | Public, read only. The controller, its model and the overlay while the dialog shows. |
| `Overlay: TsgcFMXTaskDialogOverlay (read-only)` | [TsgcFMXTaskDialogOverlay](../types/TsgcFMXTaskDialogOverlay.md) | `__property TsgcFMXTaskDialogOverlay * Overlay /* read-only */;` | Public, read only. The controller, its model and the overlay while the dialog shows. |
| `ModalResult: Integer (read-only)` | `Integer` | `__property int ModalResult /* read-only */;` | Public. The result as a System.UITypes.mr* value, the chosen radio button, the check box and the values of the input fields. |
| `RadioIndex: Integer (read-only)` | `Integer` | `__property int RadioIndex /* read-only */;` | Public. The result as a System.UITypes.mr* value, the chosen radio button, the check box and the values of the input fields. |
| `Verified: Boolean (read-only)` | `Boolean` | `__property bool Verified /* read-only */;` | Public. The result as a System.UITypes.mr* value, the chosen radio button, the check box and the values of the input fields. |
| `InputValues[aIndex: Integer]: string (read-only)` | `string` | `__property UnicodeString InputValues[aIndex: Integer] /* read-only */;` | Public. The result as a System.UITypes.mr* value, the chosen radio button, the check box and the values of the input fields. |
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
| `BiDiMode: TBiDiMode` | `TBiDiMode` | `__property TBiDiMode BiDiMode;` | The direction. With ParentBiDiMode True (the default) the dialog takes the resolved direction of its form. |
| `ParentBiDiMode: Boolean` | `Boolean` | `__property bool ParentBiDiMode;` | The direction. With ParentBiDiMode True (the default) the dialog takes the resolved direction of its form. |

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
procedure Show(aOnClose: TsgcTaskDialogCloseEvent = nil);
procedure Show(const aOnClose: TsgcTaskDialogCloseProc);
function Execute: Boolean;
function IsShowing: Boolean;
procedure ClickButton(aModalResult: Integer);
```

C++Builder

```cpp
void __fastcall Show(TsgcTaskDialogCloseEvent aOnClose = nil);
void __fastcall Show(const TsgcTaskDialogCloseProc aOnClose);
bool __fastcall Execute();
bool __fastcall IsShowing();
void __fastcall ClickButton(int aModalResult);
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

