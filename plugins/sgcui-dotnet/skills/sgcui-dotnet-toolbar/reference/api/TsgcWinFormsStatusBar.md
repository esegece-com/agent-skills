# TsgcWinFormsStatusBar

namespace: esegece.sgcToolbar
assembly: esegece.sgcToolbar.WinForms
host: WinForms
delphi: TsgcVCLStatusBar, TsgcFMXStatusBar (unit sgcToolbar_VCL)

Add `using esegece.sgcToolbar;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcToolbar_VCL

**TsgcVCLStatusBar** is the VCL status bar, Windows only. It is aligned to the bottom by default and shows its Panels: text panels, progress panels and indicator panels, fixed, AutoSize or Spring. It shows the Hint of the panel under the mouse and its size grip resizes the form. Any thread can update the panels with the four thread-safe setters. It is not a tab stop and never takes the keyboard focus, and screen readers read it and its panels, see Keyboard.

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `uint AccentColor { get; set; }` | `uint` | Colour of the progress bars, as $AARRGGBB. 0 (default) uses the accent of the theme. |
| `DockStyle Dock { get; set; }` | `DockStyle` | |
| `uint FrameCount { get; }` | `uint` | |
| `int MaxFPS { get; set; }` | `int` | The frame pacing limit of the sgcUICore control base. |
| `TsgcStatusBarModel Model { get; }` | [TsgcStatusBarModel](../types/TsgcStatusBarModel.md) | The model of the bar. See TsgcStatusBarModel. |
| `TsgcStatusBarPanelEvent OnPanelClick { get; set; }` | [TsgcStatusBarPanelEvent](../types/TsgcStatusBarPanelEvent.md) | A panel was clicked or tapped. aPanel is the panel. |
| `uint OverlayFrameCount { get; }` | `uint` | |
| `TsgcStatusBarPanels Panels { get; }` | [TsgcStatusBarPanels](../types/TsgcStatusBarPanels.md) | The panels, from left to right. See TsgcStatusBarPanels. |
| `bool SizeGrip { get; set; }` | `bool` | Draws the size grip at the right end. It resizes the parent form when the form has a sizeable border and is not maximized. Default True. See Size grip. |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](../types/TsgcUITheme.md) | utDefault (default, follows the application theme), utLight, utDark or utCustom, which uses the light colours. The indicator colours follow the theme. |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `Point ClientToLogical(Point aPoint)` | `Point` | |
| `void ContentChanged()` | `void` | |
| `TsgcUIAccElement GetAccRoot()` | [TsgcUIAccElement](../types/TsgcUIAccElement.md) | |
| `Rectangle GripRect()` | `Rectangle` | The rectangle of the size grip, empty when SizeGrip is False. |
| `Rectangle LogicalToClient(Rectangle aRect)` | `Rectangle` | |
| `void OverlayChanged()` | `void` | |
| `int PanelAtPos(int X, int Y)` | `int` | The index of the panel at a point of the control, or -1. |
| `Rectangle PanelRect(int aIndex)` | `Rectangle` | The rectangle of a panel in control coordinates. |
| `bool RenderPrint(TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale)` | `bool` | |
| `void SetIndicator(int aIndex, TsgcStatusIndicatorState aState)` | `void` | Sets the IndicatorState of a panel. Thread-safe. |
| `void SetPanelText(int aIndex, string aText)` | `void` | Sets the Text of a panel. Thread-safe, an invalid index is ignored. See Thread-safe updates. |
| `void SetPanelVisible(int aIndex, bool aValue)` | `void` | Shows or hides a panel. Thread-safe. |
| `void SetProgress(int aIndex, int aValue)` | `void` | Sets the Progress (0 to 100) of a panel. Thread-safe. |

