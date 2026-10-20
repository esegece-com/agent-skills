# TsgcWinFormsWizardButtonBar

namespace: esegece.sgcWizard
assembly: esegece.sgcWizard.WinForms
host: WinForms

Add `using esegece.sgcWizard;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `int FocusIndex { get; }` | `int` |
| `bool FocusRingVisible { get; }` | `bool` |
| `uint FrameCount { get; }` | `uint` |
| `int MaxFPS { get; set; }` | `int` |
| `uint OverlayFrameCount { get; }` | `uint` |
| `TsgcWinFormsWizard Wizard { get; }` | `TsgcWinFormsWizard` |

## Methods

| Method | Returns |
| --- | --- |
| `int ButtonAt(int X, int Y)` | `int` |
| `int ButtonCount()` | `int` |
| `Rectangle ButtonRect(int aIndex)` | `Rectangle` |
| `TsgcWizardButton Buttons(int aIndex)` | [TsgcWizardButton](../types/TsgcWizardButton.md) |
| `Point ClientToLogical(Point aPoint)` | `Point` |
| `void ContentChanged()` | `void` |
| `TsgcUIAccElement GetAccRoot()` | [TsgcUIAccElement](../types/TsgcUIAccElement.md) |
| `TsgcWizardButton[] GetButtons()` | [TsgcWizardButton[]](../types/TsgcWizardButton.md) |
| `Rectangle LogicalToClient(Rectangle aRect)` | `Rectangle` |
| `void OverlayChanged()` | `void` |
| `bool RenderPrint(TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale)` | `bool` |

