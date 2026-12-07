# TsgcWizardSteps

kind: class
unit: sgcWizard_Model

## Overview

**Unit:** sgcWizard_Model

**TsgcWizardSteps** is the owned collection of TsgcWizardStep items behind the Steps property of a stepper and of TsgcStepperModel. It is edited at design time with the standard collection editor.

### Example

```pascal
uses
  SysUtils, Forms, Classes, Controls, StdCtrls, Dialogs,
  sgcUICore_Theme, sgcWizard_Model, sgcWizard_VCL;

procedure TFeaturesForm.StepperExample;
begin
  Stepper := TsgcVCLStepper.Create(Self);
  Stepper.Parent := Self;
  Stepper.Align := alTop;
  Stepper.Height := 80;
  Stepper.Steps.AddStep('Cart', 'Review the items');
  Stepper.Steps.AddStep('Shipping', 'Address and carrier');
  Stepper.Steps.AddStep('Payment', 'Card or transfer');
  Stepper.Steps.AddStep('Done', '', 'OK');
  // AutoStates: the steps before ActiveIndex become completed
  Stepper.ActiveIndex := 1;
  Stepper.OnStepClick := StepperStepClick;
end;

procedure TFeaturesForm.StepperStepClick(Sender: TObject; aIndex: Integer;
  var aAllow: Boolean);
begin
  // aAllow False keeps the current step active
  aAllow := aIndex > 0;
end;
```

## Properties

| Delphi | Type | Description |
| --- | --- | --- |
| `Items[Index: Integer]: TsgcWizardStep` | [TsgcWizardStep](./TsgcWizardStep.md) | The default indexed property. |

## Methods

```pascal
function Add: TsgcWizardStep;
function AddStep(const aCaption: string; const aDescription: string = ''; const aGlyph: string = ''): TsgcWizardStep;
```

| Methods | Description |
| --- | --- |
| `Add` | Adds an empty step. |
| `AddStep` | Adds a step with its caption, description and glyph and returns it. |

## Method details

### Add

Adds an empty step.

```pascal
function Add: TsgcWizardStep;
```

```cpp
TsgcWizardStep * __fastcall Add();
```

**Returns:** TsgcWizardStep

### AddStep

Adds a step with its caption, description and glyph and returns it.

```pascal
function AddStep(const aCaption: string; const aDescription: string = ''; const aGlyph: string = ''): TsgcWizardStep;
```

```cpp
TsgcWizardStep * __fastcall AddStep(const UnicodeString aCaption, const UnicodeString aDescription = '', const UnicodeString aGlyph = '');
```

**Returns:** TsgcWizardStep

