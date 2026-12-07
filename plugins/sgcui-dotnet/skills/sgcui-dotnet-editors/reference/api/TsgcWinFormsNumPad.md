# TsgcWinFormsNumPad

namespace: esegece.sgcEditors
assembly: esegece.sgcEditors.WinForms
host: WinForms
delphi: TsgcVCLNumPad, TsgcFMXNumPad (unit sgcEditors_VCL_NumPad)

Add `using esegece.sgcEditors;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `uint AccentColor { get; set; }` | `uint` |
| `Control Associate { get; set; }` | `Control` |
| `int Decimals { get; set; }` | `int` |
| `uint FrameCount { get; }` | `uint` |
| `int KeySize { get; set; }` | `int` |
| `int MaxFPS { get; set; }` | `int` |
| `double MaxValue { get; set; }` | `double` |
| `double MinValue { get; set; }` | `double` |
| `TsgcNumPadModel Model { get; }` | [TsgcNumPadModel](../types/TsgcNumPadModel.md) |
| `TsgcUINotifyEvent OnCancel { get; set; }` | [TsgcUINotifyEvent](../types/TsgcUINotifyEvent.md) |
| `TsgcEditorNumPadCommitEvent OnCommit { get; set; }` | [TsgcEditorNumPadCommitEvent](../types/TsgcEditorNumPadCommitEvent.md) |
| `uint OverlayFrameCount { get; }` | `uint` |
| `bool ShowLimits { get; set; }` | `bool` |
| `bool ShowSign { get; set; }` | `bool` |
| `bool TabStop { get; set; }` | `bool` |
| `Control Target { get; }` | `Control` |
| `TsgcUITextStyle TextStyle { get; set; }` | [TsgcUITextStyle](../types/TsgcUITextStyle.md) |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](../types/TsgcUITheme.md) |
| `TsgcWinFormsValidator Validator { get; set; }` | [TsgcWinFormsValidator](../types/TsgcWinFormsValidator.md) |

## Methods

| Method | Returns |
| --- | --- |
| `void Cancel()` | `void` |
| `Point ClientToLogical(Point aPoint)` | `Point` |
| `bool Commit()` | `bool` |
| `void ContentChanged()` | `void` |
| `TsgcUIAccElement GetAccRoot()` | [TsgcUIAccElement](../types/TsgcUIAccElement.md) |
| `double GetScale()` | `double` |
| `Rectangle LogicalToClient(Rectangle aRect)` | `Rectangle` |
| `void OverlayChanged()` | `void` |
| `bool PressKey(TsgcEditorNumPadKey aKey)` | `bool` |
| `bool RenderPrint(TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale)` | `bool` |

