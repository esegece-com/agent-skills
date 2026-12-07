# TsgcWinFormsNumPadPopup

namespace: esegece.sgcEditors
assembly: esegece.sgcEditors.WinForms
host: WinForms
delphi: TsgcVCLNumPadPopup, TsgcFMXNumPadPopup (unit sgcEditors_VCL_NumPad)

Add `using esegece.sgcEditors;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `uint AccentColor { get; set; }` | `uint` |
| `Control Associate { get; set; }` | `Control` |
| `bool AutoPopup { get; set; }` | `bool` |
| `int Decimals { get; set; }` | `int` |
| `bool IsOpen { get; }` | `bool` |
| `int KeySize { get; set; }` | `int` |
| `double MaxValue { get; set; }` | `double` |
| `double MinValue { get; set; }` | `double` |
| `TsgcUINotifyEvent OnCancel { get; set; }` | [TsgcUINotifyEvent](../types/TsgcUINotifyEvent.md) |
| `TsgcUINotifyEvent OnCloseUp { get; set; }` | [TsgcUINotifyEvent](../types/TsgcUINotifyEvent.md) |
| `TsgcEditorNumPadCommitEvent OnCommit { get; set; }` | [TsgcEditorNumPadCommitEvent](../types/TsgcEditorNumPadCommitEvent.md) |
| `TsgcUINotifyEvent OnPopup { get; set; }` | [TsgcUINotifyEvent](../types/TsgcUINotifyEvent.md) |
| `TsgcWinFormsNumPad Pad { get; }` | `TsgcWinFormsNumPad` |
| `bool ShowLimits { get; set; }` | `bool` |
| `bool ShowSign { get; set; }` | `bool` |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](../types/TsgcUITheme.md) |
| `TsgcWinFormsValidator Validator { get; set; }` | [TsgcWinFormsValidator](../types/TsgcWinFormsValidator.md) |

## Methods

| Method | Returns |
| --- | --- |
| `void Close(bool aCancel)` | `void` |
| `void ClosePopup()` | `void` |
| `void Popup(Control aControl)` | `void` |

