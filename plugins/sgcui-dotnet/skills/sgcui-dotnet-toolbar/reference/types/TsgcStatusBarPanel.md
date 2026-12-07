# TsgcStatusBarPanel

namespace: esegece.sgcToolbar
assembly: esegece.sgcToolbar

## Overview

**Unit:** sgcToolbar_Model

**TsgcStatusBarPanel** is one panel of a status bar, a TCollectionItem of TsgcStatusBarPanels. Text, Progress, IndicatorState and Visible are guarded by the lock of the model.

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `TAlignment Alignment { get; set; }` | `TAlignment` | taLeftJustify (default), taCenter or taRightJustify. |
| `bool AutoSize { get; set; }` | `bool` | The width follows the text, and the dot of an indicator. Default False. |
| `TsgcUIRect BoundsRect { get; }` | [TsgcUIRect](TsgcUIRect.md) | The rectangle of the last layout, in device pixels. |
| `TsgcStatusBarPanels Collection { get; }` | [TsgcStatusBarPanels](TsgcStatusBarPanels.md) | |
| `string Hint { get; set; }` | `string` | The hint shown over the panel. |
| `int Index { get; }` | `int` | |
| `TsgcStatusIndicatorState IndicatorState { get; set; }` | [TsgcStatusIndicatorState](TsgcStatusIndicatorState.md) | The state of a spkIndicator panel: sisOff (default), sisOk, sisWarning or sisError. |
| `TsgcStatusPanelKind Kind { get; set; }` | `TsgcStatusPanelKind` | spkText (default), spkProgress or spkIndicator. See Progress and indicators. |
| `int Progress { get; set; }` | `int` | The value of a spkProgress panel, 0 to 100. Default 0. |
| `bool Spring { get; set; }` | `bool` | The spring panels share the width left by the others. Default False. See Status panels. |
| `int Tag { get; set; }` | `int` | A free value for your code. |
| `string Text { get; set; }` | `string` | The text of a text or indicator panel. |
| `bool Visible { get; set; }` | `bool` | Shows or hides the panel (default True). A hidden panel takes no width, is never hit (no click, no hint), and Spring panels share the width it leaves. |
| `int Width { get; set; }` | `int` | Width in logical pixels when neither AutoSize nor Spring is set. Default 100. |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `void Assign(object Source)` | `void` | |
| `string ToString()` | `string` | |

