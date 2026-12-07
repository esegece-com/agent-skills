# TsgcWizardStep

namespace: esegece.sgcWizard
assembly: esegece.sgcWizard

## Overview

**Unit:** sgcWizard_Model

**TsgcWizardStep** is a step of a stepper, an item of TsgcWizardSteps. In a wizard the steps of the band are created from the pages, so the application sets the page properties instead.

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `string Caption { get; set; }` | `string` | The caption drawn below the circle (horizontal) or to its right (vertical). |
| `TsgcUIRect CircleRect { get; }` | [TsgcUIRect](TsgcUIRect.md) | Public, read only. The results of the last Layout: whether the step got a slot, its 1 based number among the visible steps, and its circle and label rectangles in device pixels. |
| `TsgcWizardSteps Collection { get; }` | [TsgcWizardSteps](TsgcWizardSteps.md) | |
| `string Description { get; set; }` | `string` | The second line of the label, drawn while ShowDescriptions is True, and the hint of the step. |
| `bool Enabled { get; set; }` | `bool` | A disabled step is drawn with faded colours and cannot be clicked. Default True. |
| `string Glyph { get; set; }` | `string` | A short text drawn in the circle. Empty draws the step number. |
| `int Index { get; }` | `int` | |
| `TsgcUIRect LabelRect { get; }` | [TsgcUIRect](TsgcUIRect.md) | Public, read only. The results of the last Layout: whether the step got a slot, its 1 based number among the visible steps, and its circle and label rectangles in device pixels. |
| `int Number { get; }` | `int` | Public, read only. The results of the last Layout: whether the step got a slot, its 1 based number among the visible steps, and its circle and label rectangles in device pixels. |
| `bool Shown { get; }` | `bool` | Public, read only. The results of the last Layout: whether the step got a slot, its 1 based number among the visible steps, and its circle and label rectangles in device pixels. |
| `TsgcWizardStepState State { get; set; }` | `TsgcWizardStepState` | wssPending (default), wssActive, wssCompleted, wssError or wssSkipped. See Step states. |
| `long Tag { get; set; }` | `long` | Free for the application. Default 0. |
| `bool Visible { get; set; }` | `bool` | A hidden step gets no slot and no number, and keeps its state. Default True. |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `void Assign(TsgcWizardStep Source)` | `void` | |
| `string CircleText()` | `string` | The text drawn in the circle: Glyph, or Number when Glyph is empty. |

