# TsgcWpfStepper - Example

From the shipped demo `Wizard\StepperWpf\MainWindow.xaml.cs`, trimmed to the parts that touch
`TsgcWpfStepper`. Open the demo for the whole program.

```csharp
using System;
using System.Collections.Generic;
using System.IO;
using System.Windows;
using System.Windows.Threading;
using esegece.sgcUICore;
using esegece.sgcWizard;

        private void DoInitStepper(TsgcWpfStepper aStepper)
        {
            aStepper.AutoStates = true;
            aStepper.Clickable = true;
            aStepper.Steps.AddStep("Cart", "Review the items");
            aStepper.Steps.AddStep("Address", "Where to ship");
            aStepper.Steps.AddStep("Shipping", "Carrier and speed");
            aStepper.Steps.AddStep("Payment", "Card or transfer");
            aStepper.Steps.AddStep("Confirm", "Place the order");
            aStepper.ActiveIndex = 0;
            aStepper.OnStepClick = StepperStepClick;
            aStepper.OnActiveChange = StepperActiveChange;
        }

        private void StepperStepClick(object Sender, int aIndex, ref bool aAllow)
        {
            // a completed step (or an error step before the active one) was clicked;
            // keep both steppers in sync instead of letting only this one move
            DoLog("Step clicked: " + ((TsgcWpfStepper)Sender).Steps[aIndex].Caption);
            aAllow = false;
            DoSetActive(aIndex);
        }
```
