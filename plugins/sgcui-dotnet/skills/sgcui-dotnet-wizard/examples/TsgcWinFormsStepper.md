# TsgcWinFormsStepper - Example

From the shipped demo `Wizard\Stepper\Program.cs`, trimmed to the parts that touch
`TsgcWinFormsStepper`. Open the demo for the whole program.

```csharp
using System;
using System.Collections.Generic;
using System.Drawing;
using System.IO;
using System.Windows.Forms;
using esegece.sgcUICore;
using esegece.sgcWizard;

        private readonly TsgcWinFormsStepper stpHorizontal;
        private readonly TsgcWinFormsStepper stpVertical;
        private TsgcWinFormsStepper NewStepper(TsgcWizardOrientation aOrientation)
        {
            TsgcWinFormsStepper oStepper = new TsgcWinFormsStepper();
            oStepper.Orientation = aOrientation;
            oStepper.AutoStates = true;
            oStepper.Clickable = true;
            oStepper.Steps.AddStep("Cart", "Review the items");
            oStepper.Steps.AddStep("Address", "Where to ship");
            oStepper.Steps.AddStep("Shipping", "Carrier and speed");
            oStepper.Steps.AddStep("Payment", "Card or transfer");
            oStepper.Steps.AddStep("Confirm", "Place the order");
            oStepper.ActiveIndex = 0;
            oStepper.OnStepClick = StepperStepClick;
            oStepper.OnActiveChange = StepperActiveChange;
            return oStepper;
        }

        private void StepperStepClick(object Sender, int aIndex, ref bool aAllow)
        {
            // a completed step (or an error step before the active one) was clicked;
            // keep both steppers in sync instead of letting only this one move
            DoLog("Step clicked: " + ((TsgcWinFormsStepper)Sender).Steps[aIndex].Caption);
            aAllow = false;
            DoSetActive(aIndex);
        }
```
