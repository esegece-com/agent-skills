# TsgcTaskDialogModel

namespace: esegece.sgcNavigation
assembly: esegece.sgcNavigation

## Properties

| Property | Type |
| --- | --- |
| `TsgcTaskDialogButtons Buttons { get; }` | [TsgcTaskDialogButtons](TsgcTaskDialogButtons.md) |
| `TsgcTaskDialogCommonButton CancelButton { get; set; }` | [TsgcTaskDialogCommonButton](TsgcTaskDialogCommonButton.md) |
| `string Caption { get; set; }` | `string` |
| `string CollapseButtonCaption { get; set; }` | `string` |
| `TsgcTaskDialogCommonButtons CommonButtons { get; set; }` | [TsgcTaskDialogCommonButtons](TsgcTaskDialogCommonButtons.md) |
| `TsgcTaskDialogCommonButton DefaultButton { get; set; }` | [TsgcTaskDialogCommonButton](TsgcTaskDialogCommonButton.md) |
| `int DefaultRadio { get; set; }` | `int` |
| `string ExpandButtonCaption { get; set; }` | `string` |
| `bool Expanded { get; set; }` | `bool` |
| `string ExpandedText { get; set; }` | `string` |
| `TsgcTaskDialogIcon FooterIcon { get; set; }` | [TsgcTaskDialogIcon](TsgcTaskDialogIcon.md) |
| `string FooterText { get; set; }` | `string` |
| `int HelpContext { get; set; }` | `int` |
| `TsgcTaskDialogIcon Icon { get; set; }` | [TsgcTaskDialogIcon](TsgcTaskDialogIcon.md) |
| `TsgcTaskDialogInputs Inputs { get; }` | [TsgcTaskDialogInputs](TsgcTaskDialogInputs.md) |
| `TsgcUINotifyEvent OnChange { get; set; }` | [TsgcUINotifyEvent](TsgcUINotifyEvent.md) |
| `TsgcTaskDialogOptions Options { get; set; }` | [TsgcTaskDialogOptions](TsgcTaskDialogOptions.md) |
| `TsgcTaskDialogPlacement Placement { get; set; }` | [TsgcTaskDialogPlacement](TsgcTaskDialogPlacement.md) |
| `int ProgressMax { get; set; }` | `int` |
| `int ProgressMin { get; set; }` | `int` |
| `int ProgressPosition { get; set; }` | `int` |
| `TsgcTaskDialogProgressState ProgressState { get; set; }` | [TsgcTaskDialogProgressState](TsgcTaskDialogProgressState.md) |
| `TsgcTaskDialogRadios Radios { get; }` | [TsgcTaskDialogRadios](TsgcTaskDialogRadios.md) |
| `bool ShowProgress { get; set; }` | `bool` |
| `string Text { get; set; }` | `string` |
| `int Timeout { get; set; }` | `int` |
| `string Title { get; set; }` | `string` |
| `bool VerificationChecked { get; set; }` | `bool` |
| `string VerificationText { get; set; }` | `string` |
| `int Width { get; set; }` | `int` |

## Methods

| Method | Returns |
| --- | --- |
| `void Assign(TsgcTaskDialogModel aSource)` | `void` |
| `bool HasCommonButton(TsgcTaskDialogCommonButton aButton)` | `bool` |
| `bool HasOption(TsgcTaskDialogOption aOption)` | `bool` |
| `void SetupMessage(string aText, string aCaption, TsgcTaskDialogIcon aIcon, TsgcTaskDialogCommonButtons aButtons, TsgcTaskDialogCommonButton aDefault)` | `void` |

