# TsgcStatusBarModel

namespace: esegece.sgcToolbar
assembly: esegece.sgcToolbar

## Overview

**Unit:** sgcToolbar_Model

**TsgcStatusBarModel** is the framework neutral model of a status bar. Every status bar owns one, available through its **Model** property. Its three setters are thread-safe: they take the lock of the model, change the value and fire OnChange from the calling thread, and only when the value changed. Every other property is meant for the main thread.

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `uint AccentColor { get; set; }` | `uint` | The published properties of the status bar, see TsgcVCLStatusBar. |
| `TsgcUIRect GripRect { get; }` | [TsgcUIRect](TsgcUIRect.md) | The size grip of the last layout in device pixels, empty when SizeGrip is False. |
| `TsgcUINotifyEvent OnChange { get; set; }` | [TsgcUINotifyEvent](TsgcUINotifyEvent.md) | The model changed. After a thread-safe setter it fires in the calling thread, and the bars marshal the repaint to the main thread. |
| `object Owner { get; set; }` | `object` | The component that owns the model, used for the name path at design time. |
| `TsgcStatusBarPanels Panels { get; set; }` | [TsgcStatusBarPanels](TsgcStatusBarPanels.md) | The published properties of the status bar, see TsgcVCLStatusBar. |
| `bool SizeGrip { get; set; }` | `bool` | The published properties of the status bar, see TsgcVCLStatusBar. |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](TsgcUITheme.md) | The published properties of the status bar, see TsgcVCLStatusBar. |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `void Assign(object Source)` | `void` | |
| `void BeginUpdate()` | `void` | Groups changes into a single OnChange. |
| `void EndUpdate()` | `void` | Groups changes into a single OnChange. |
| `uint GetAccent()` | `uint` | AccentColor, or the accent of the theme when it is 0. |
| `uint GetIndicatorColor(TsgcStatusIndicatorState aState)` | `uint` | The colour of an indicator state in the current theme. |
| `int HitTest(double aX, double aY)` | `int` | The panel at a point of the last layout, or -1. |
| `void Layout(int aWidth, int aHeight, double aScale, TsgcUICanvas aCanvas)` | `void` | Computes the panel rectangles: the fixed widths first, then the AutoSize panels by their text, then the Spring panels share what is left, never below 0. The size grip is reserved at the right when SizeGrip is True. |
| `void Layout(int aWidth, int aHeight, double aScale, TsgcToolbarMeasureEvent aMeasure)` | `void` | Computes the panel rectangles: the fixed widths first, then the AutoSize panels by their text, then the Spring panels share what is left, never below 0. The size grip is reserved at the right when SizeGrip is True. |
| `void Lock()` | `void` | The lock that guards Text, Progress, IndicatorState and Visible. |
| `void Render(TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale)` | `void` | Paint the bar on a canvas or write it as an image, as for TsgcToolbarModel. |
| `void SaveToSVG(Stream aStream, int aWidth, int aHeight, double aScale)` | `void` | Paint the bar on a canvas or write it as an image, as for TsgcToolbarModel. |
| `void SaveToSVG(string aFileName, int aWidth, int aHeight, double aScale)` | `void` | Paint the bar on a canvas or write it as an image, as for TsgcToolbarModel. |
| `void SetIndicator(int aIndex, TsgcStatusIndicatorState aState)` | `void` | The thread-safe setters. An invalid index is ignored. SetPanelVisible shows or hides a panel, and OnChange fires only when the value changed. |
| `void SetPanelText(int aIndex, string aText)` | `void` | The thread-safe setters. An invalid index is ignored. SetPanelVisible shows or hides a panel, and OnChange fires only when the value changed. |
| `void SetPanelVisible(int aIndex, bool aValue)` | `void` | The thread-safe setters. An invalid index is ignored. SetPanelVisible shows or hides a panel, and OnChange fires only when the value changed. |
| `void SetProgress(int aIndex, int aValue)` | `void` | The thread-safe setters. An invalid index is ignored. SetPanelVisible shows or hides a panel, and OnChange fires only when the value changed. |
| `void Unlock()` | `void` | The lock that guards Text, Progress, IndicatorState and Visible. |

