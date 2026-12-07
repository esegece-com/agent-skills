# TsgcFMXTaskDialog

kind: class
unit: sgcNavigation_Dialog_FMX

## Properties

| Delphi | Type |
| --- | --- |
| `Controller: TsgcTaskDialogController (read-only)` | `TsgcTaskDialogController` |
| `Model: TsgcTaskDialogModel (read-only)` | `TsgcTaskDialogModel` |
| `Overlay: TsgcFMXTaskDialogOverlay (read-only)` | `TsgcFMXTaskDialogOverlay` |
| `ModalResult: Integer (read-only)` | `Integer` |
| `RadioIndex: Integer (read-only)` | `Integer` |
| `Verified: Boolean (read-only)` | `Boolean` |
| `InputValues[aIndex: Integer]: string (read-only)` | `string` |
| `Caption: string` | `string` |
| `Title: string` | `string` |
| `Text: string` | `string` |
| `Icon: TsgcTaskDialogIcon` | `TsgcTaskDialogIcon` |
| `CommonButtons: TsgcTaskDialogCommonButtons` | `TsgcTaskDialogCommonButtons` |
| `DefaultButton: TsgcTaskDialogCommonButton` | `TsgcTaskDialogCommonButton` |
| `CancelButton: TsgcTaskDialogCommonButton` | `TsgcTaskDialogCommonButton` |
| `Buttons: TsgcTaskDialogButtons` | `TsgcTaskDialogButtons` |
| `Radios: TsgcTaskDialogRadios` | `TsgcTaskDialogRadios` |
| `DefaultRadio: Integer` | `Integer` |
| `Inputs: TsgcTaskDialogInputs` | `TsgcTaskDialogInputs` |
| `VerificationText: string` | `string` |
| `VerificationChecked: Boolean` | `Boolean` |
| `ExpandedText: string` | `string` |
| `ExpandButtonCaption: string` | `string` |
| `CollapseButtonCaption: string` | `string` |
| `Expanded: Boolean` | `Boolean` |
| `FooterText: string` | `string` |
| `FooterIcon: TsgcTaskDialogIcon` | `TsgcTaskDialogIcon` |
| `ShowProgress: Boolean` | `Boolean` |
| `ProgressMin: Integer` | `Integer` |
| `ProgressMax: Integer` | `Integer` |
| `ProgressPosition: Integer` | `Integer` |
| `ProgressState: TsgcTaskDialogProgressState` | `TsgcTaskDialogProgressState` |
| `Timeout: Integer` | `Integer` |
| `Options: TsgcTaskDialogOptions` | `TsgcTaskDialogOptions` |
| `Width: Integer` | `Integer` |
| `Placement: TsgcTaskDialogPlacement` | `TsgcTaskDialogPlacement` |
| `HelpContext: Integer` | `Integer` |
| `Theme: TsgcUITheme` | `TsgcUITheme` |
| `BiDiMode: TBiDiMode` | `TBiDiMode` |
| `ParentBiDiMode: Boolean` | `Boolean` |

## Events

| Delphi | Type |
| --- | --- |
| `OnButtonClicked: TsgcTaskDialogButtonEvent` | `TsgcTaskDialogButtonEvent` |
| `OnRadioClicked: TsgcTaskDialogIndexEvent` | `TsgcTaskDialogIndexEvent` |
| `OnVerificationClicked: TsgcTaskDialogCheckEvent` | `TsgcTaskDialogCheckEvent` |
| `OnExpanded: TsgcTaskDialogCheckEvent` | `TsgcTaskDialogCheckEvent` |
| `OnHelp: TNotifyEvent` | `TNotifyEvent` |
| `OnClose: TsgcTaskDialogCloseEvent` | `TsgcTaskDialogCloseEvent` |

## Methods

```pascal
procedure Show(aOnClose: TsgcTaskDialogCloseEvent = nil);
procedure Show(const aOnClose: TsgcTaskDialogCloseProc);
function Execute: Boolean;
function IsShowing: Boolean;
procedure ClickButton(aModalResult: Integer);
```

