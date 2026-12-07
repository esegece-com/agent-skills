# TsgcTaskDialogModel

kind: class
unit: sgcNavigation_Dialog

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

### Example

A message box written as a PNG at scale 2, for example for the documentation of an application:

```pascal
uses
  Classes, SysUtils,
  sgcUICore_Theme, sgcNavigation_Dialog, sgcNavigation_Dialog_Render;

procedure SaveBackupDialog;
var
  oDialog: TsgcTaskDialogController;
begin
  oDialog := TsgcTaskDialogController.Create(nil);
  try
    oDialog.Model.SetupMessage('Every file was copied to the server.',
      'Backup', dicSuccess, [dcbOK], dcbOK);
    oDialog.Model.Title := 'Backup complete';
    sgcNavigationDialogSaveToPNG(oDialog, 'backup.png', utLight, 2);
  finally
    oDialog.Free;
  end;
end;
```

```cpp
#include "sgcUICore_Theme.hpp"
#include "sgcNavigation_Dialog.hpp"
#include "sgcNavigation_Dialog_Render.hpp"

void SaveBackupDialog()
{
  TsgcTaskDialogController *oDialog = new TsgcTaskDialogController(NULL);
  try
  {
    oDialog->Model->SetupMessage("Every file was copied to the server.",
      "Backup", dicSuccess, TsgcTaskDialogCommonButtons() << dcbOK, dcbOK);
    oDialog->Model->Title = "Backup complete";
    sgcNavigationDialogSaveToPNG(oDialog, "backup.png", utLight, 2);
  }
  __finally
  {
    delete oDialog;
  }
}
```

## Properties

| Delphi | Type | Description |
| --- | --- | --- |
| `Caption: string` | `string` | The window title. Empty takes the name of the icon, else the application title. |
| `Title: string` | `string` | The main instruction. |
| `Text: string` | `string` | The content under the main instruction. |
| `Icon: TsgcTaskDialogIcon` | [TsgcTaskDialogIcon](./TsgcTaskDialogIcon.md) | dicNone (default), dicInformation, dicWarning, dicError, dicQuestion, dicSuccess or dicShield. |
| `CommonButtons: TsgcTaskDialogCommonButtons` | `TsgcTaskDialogCommonButtons` | A set of dcbOK, dcbYes, dcbNo, dcbAbort, dcbRetry, dcbIgnore, dcbAll, dcbNoToAll, dcbYesToAll, dcbCancel, dcbClose and dcbHelp. [dcbOK] by default. |
| `DefaultButton: TsgcTaskDialogCommonButton` | [TsgcTaskDialogCommonButton](./TsgcTaskDialogCommonButton.md) | The default common button, dcbOK by default. A custom button with Default True wins. |
| `CancelButton: TsgcTaskDialogCommonButton` | [TsgcTaskDialogCommonButton](./TsgcTaskDialogCommonButton.md) | The common button of Esc and of the close box, dcbCancel by default. A custom button with Cancel True wins. |
| `Buttons: TsgcTaskDialogButtons` | [TsgcTaskDialogButtons](./TsgcTaskDialogButtons.md) | The custom buttons, or the command links with dopCommandLinks. |
| `Radios: TsgcTaskDialogRadios` | [TsgcTaskDialogRadios](./TsgcTaskDialogRadios.md) | The radio buttons. |
| `DefaultRadio: Integer` | `Integer` | The radio button selected when the dialog shows, 0 by default. Out of range selects the first one. Ignored with dopNoDefaultRadio. |
| `Inputs: TsgcTaskDialogInputs` | [TsgcTaskDialogInputs](./TsgcTaskDialogInputs.md) | The input fields. |
| `VerificationText: string` | `string` | The caption and the initial state of the verification check box. Empty shows no check box. |
| `VerificationChecked: Boolean` | `Boolean` | The caption and the initial state of the verification check box. Empty shows no check box. |
| `ExpandedText: string` | `string` | The details. Empty shows no details toggle. |
| `ExpandButtonCaption: string` | `string` | The captions of the details toggle. Empty uses Show details and Hide details. |
| `CollapseButtonCaption: string` | `string` | The captions of the details toggle. Empty uses Show details and Hide details. |
| `Expanded: Boolean` | `Boolean` | The details show when the dialog opens. False by default. |
| `FooterText: string` | `string` | The footer and its small icon. |
| `FooterIcon: TsgcTaskDialogIcon` | [TsgcTaskDialogIcon](./TsgcTaskDialogIcon.md) | The footer and its small icon. |
| `ShowProgress: Boolean` | `Boolean` | Shows the progress bar. False by default. |
| `ProgressMin: Integer` | `Integer` | The range, 0 to 100 by default, and the position. |
| `ProgressMax: Integer` | `Integer` | The range, 0 to 100 by default, and the position. |
| `ProgressPosition: Integer` | `Integer` | The range, 0 to 100 by default, and the position. |
| `ProgressState: TsgcTaskDialogProgressState` | [TsgcTaskDialogProgressState](./TsgcTaskDialogProgressState.md) | ndsNormal (default), ndsPaused, ndsError or ndsMarquee. |
| `Timeout: Integer` | `Integer` | Milliseconds before the dialog closes with the default button, 0 (default) for none. |
| `Options: TsgcTaskDialogOptions` | `TsgcTaskDialogOptions` | dopAllowCancel (Esc closes with Cancel when no cancel button is shown), dopCommandLinks, dopExpandFooterArea (the details show in the footer area), dopNoDefaultRadio and dopShowCountdown. [dopAllowCancel] by default. |
| `Width: Integer` | `Integer` | The width in logical pixels, 440 by default and 320 at least. |
| `Placement: TsgcTaskDialogPlacement` | [TsgcTaskDialogPlacement](./TsgcTaskDialogPlacement.md) | ndlOwnerCenter (default) or ndlScreenCenter. |
| `HelpContext: Integer` | `Integer` | The help topic of dcbHelp and F1. |

## Events

| Delphi | Type | Description |
| --- | --- | --- |
| `OnChange: TNotifyEvent` | `TNotifyEvent` | TNotifyEvent. A property changed. |

## Methods

```pascal
procedure Assign(Source: TPersistent);
procedure SetupMessage(const aText, aCaption: string; aIcon: TsgcTaskDialogIcon; aButtons: TsgcTaskDialogCommonButtons; aDefault: TsgcTaskDialogCommonButton);
```

| Methods | Description |
| --- | --- |
| `Assign` | Copies another model. |
| `SetupMessage` | Sets up a message box in one call and clears the custom parts. |

## Method details

### Assign

Copies another model.

```pascal
procedure Assign(Source: TPersistent);
```

```cpp
void __fastcall Assign(TPersistent * Source);
```

### SetupMessage

Sets up a message box in one call and clears the custom parts.

```pascal
procedure SetupMessage(const aText, aCaption: string; aIcon: TsgcTaskDialogIcon; aButtons: TsgcTaskDialogCommonButtons; aDefault: TsgcTaskDialogCommonButton);
```

```cpp
void __fastcall SetupMessage(const UnicodeString aText, const UnicodeString aCaption, TsgcTaskDialogIcon aIcon, TsgcTaskDialogCommonButtons aButtons, TsgcTaskDialogCommonButton aDefault);
```

