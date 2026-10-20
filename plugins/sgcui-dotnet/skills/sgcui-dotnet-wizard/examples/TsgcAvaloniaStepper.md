# TsgcAvaloniaStepper - Example

From the shipped demo `Wizard\StepperAvalonia\Program.cs`, trimmed to the parts that touch
`TsgcAvaloniaStepper`. Open the demo for the whole program.

```csharp
using System;
using System.Collections.Generic;
using System.IO;
using Avalonia;
using Avalonia.Controls;
using Avalonia.Controls.ApplicationLifetimes;
using Avalonia.Layout;
using Avalonia.Media;
using Avalonia.Themes.Fluent;
using Avalonia.Threading;
using esegece.sgcUICore;
using esegece.sgcWizard;

        private readonly TsgcAvaloniaStepper stpHorizontal;
        private readonly TsgcAvaloniaStepper stpVertical;
        private TsgcAvaloniaStepper NewStepper(TsgcWizardOrientation aOrientation)
        {
            TsgcAvaloniaStepper oStepper = new TsgcAvaloniaStepper();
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
            DoLog("Step clicked: " + ((TsgcAvaloniaStepper)Sender).Steps[aIndex].Caption);
            aAllow = false;
            DoSetActive(aIndex);
        }
```
