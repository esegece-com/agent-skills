# TsgcWizardStep

kind: class
unit: sgcWizard_Model

## Overview

**Unit:** sgcWizard_Model

**TsgcWizardStep** is a step of a stepper, an item of TsgcWizardSteps. In a wizard the steps of the band are created from the pages, so the application sets the page properties instead.

### Example

```pascal
uses
  SysUtils, Forms, Classes, Controls, StdCtrls, Dialogs,
  sgcUICore_Theme, sgcWizard_Model, sgcWizard_VCL;

procedure TFeaturesForm.StepsExample;
var
  oStep: TsgcWizardStep;
begin
  Stepper.Steps.Clear;
  oStep := Stepper.Steps.Add;
  oStep.Caption := 'Upload';
  oStep.Description := 'Choose the files';
  oStep := Stepper.Steps.AddStep('Review', 'Check the preview');
  oStep.Glyph := 'R';
  // a hidden step gets no slot and no number
  Stepper.Steps.AddStep('Advanced').Visible := False;
  Stepper.Steps.AddStep('Publish');
  Stepper.ActiveIndex := 0;
end;
```

## Properties

| Delphi | Type | Description |
| --- | --- | --- |
| `Shown: Boolean (read-only)` | `Boolean` | Public, read only. The results of the last Layout: whether the step got a slot, its 1 based number among the visible steps, and its circle and label rectangles in device pixels. |
| `Number: Integer (read-only)` | `Integer` | Public, read only. The results of the last Layout: whether the step got a slot, its 1 based number among the visible steps, and its circle and label rectangles in device pixels. |
| `CircleRect: TsgcUIRect (read-only)` | [TsgcUIRect](./TsgcUIRect.md) | Public, read only. The results of the last Layout: whether the step got a slot, its 1 based number among the visible steps, and its circle and label rectangles in device pixels. |
| `LabelRect: TsgcUIRect (read-only)` | [TsgcUIRect](./TsgcUIRect.md) | Public, read only. The results of the last Layout: whether the step got a slot, its 1 based number among the visible steps, and its circle and label rectangles in device pixels. |
| `Caption: string` | `string` | The caption drawn below the circle (horizontal) or to its right (vertical). |
| `Description: string` | `string` | The second line of the label, drawn while ShowDescriptions is True, and the hint of the step. |
| `Glyph: string` | `string` | A short text drawn in the circle. Empty draws the step number. |
| `State: TsgcWizardStepState` | [TsgcWizardStepState](./TsgcWizardStepState.md) | wssPending (default), wssActive, wssCompleted, wssError or wssSkipped. See Step states. |
| `Enabled: Boolean` | `Boolean` | A disabled step is drawn with faded colours and cannot be clicked. Default True. |
| `Visible: Boolean` | `Boolean` | A hidden step gets no slot and no number, and keeps its state. Default True. |
| `Tag: TsgcWizardTag` | `TsgcWizardTag` | Free for the application. Default 0. |

## Methods

```pascal
procedure Assign(Source: TPersistent);
function CircleText: string;
```

| Methods | Description |
| --- | --- |
| `CircleText` | The text drawn in the circle: Glyph, or Number when Glyph is empty. |

## Method details

### CircleText

The text drawn in the circle: Glyph, or Number when Glyph is empty.

```pascal
function CircleText: string;
```

```cpp
UnicodeString __fastcall CircleText();
```

**Returns:** string

