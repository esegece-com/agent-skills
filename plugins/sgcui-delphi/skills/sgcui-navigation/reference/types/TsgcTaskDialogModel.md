# TsgcTaskDialogModel

kind: class
unit: sgcNavigation_Dialog

## Properties

| Delphi | Type |
| --- | --- |
| `Caption: string` | `string` |
| `Title: string` | `string` |
| `Text: string` | `string` |
| `Icon: TsgcTaskDialogIcon` | [TsgcTaskDialogIcon](./TsgcTaskDialogIcon.md) |
| `CommonButtons: TsgcTaskDialogCommonButtons` | `TsgcTaskDialogCommonButtons` |
| `DefaultButton: TsgcTaskDialogCommonButton` | [TsgcTaskDialogCommonButton](./TsgcTaskDialogCommonButton.md) |
| `CancelButton: TsgcTaskDialogCommonButton` | [TsgcTaskDialogCommonButton](./TsgcTaskDialogCommonButton.md) |
| `Buttons: TsgcTaskDialogButtons` | [TsgcTaskDialogButtons](./TsgcTaskDialogButtons.md) |
| `Radios: TsgcTaskDialogRadios` | [TsgcTaskDialogRadios](./TsgcTaskDialogRadios.md) |
| `DefaultRadio: Integer` | `Integer` |
| `Inputs: TsgcTaskDialogInputs` | [TsgcTaskDialogInputs](./TsgcTaskDialogInputs.md) |
| `VerificationText: string` | `string` |
| `VerificationChecked: Boolean` | `Boolean` |
| `ExpandedText: string` | `string` |
| `ExpandButtonCaption: string` | `string` |
| `CollapseButtonCaption: string` | `string` |
| `Expanded: Boolean` | `Boolean` |
| `FooterText: string` | `string` |
| `FooterIcon: TsgcTaskDialogIcon` | [TsgcTaskDialogIcon](./TsgcTaskDialogIcon.md) |
| `ShowProgress: Boolean` | `Boolean` |
| `ProgressMin: Integer` | `Integer` |
| `ProgressMax: Integer` | `Integer` |
| `ProgressPosition: Integer` | `Integer` |
| `ProgressState: TsgcTaskDialogProgressState` | [TsgcTaskDialogProgressState](./TsgcTaskDialogProgressState.md) |
| `Timeout: Integer` | `Integer` |
| `Options: TsgcTaskDialogOptions` | `TsgcTaskDialogOptions` |
| `Width: Integer` | `Integer` |
| `Placement: TsgcTaskDialogPlacement` | [TsgcTaskDialogPlacement](./TsgcTaskDialogPlacement.md) |
| `HelpContext: Integer` | `Integer` |

## Events

| Delphi | Type |
| --- | --- |
| `OnChange: TNotifyEvent` | `TNotifyEvent` |

## Methods

```pascal
procedure Assign(Source: TPersistent);
procedure SetupMessage(const aText, aCaption: string; aIcon: TsgcTaskDialogIcon; aButtons: TsgcTaskDialogCommonButtons; aDefault: TsgcTaskDialogCommonButton);
```

