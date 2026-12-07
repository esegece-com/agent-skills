# TsgcAvaloniaWizardPage - Example

From the shipped demo `Wizard\OnboardingAvalonia\Program.cs`, trimmed to the parts that touch
`TsgcAvaloniaWizardPage`. Open the demo for the whole program.

```csharp
using System;
using System.Collections.Generic;
using System.IO;
using System.Threading.Tasks;
using Avalonia;
using Avalonia.Controls;
using Avalonia.Controls.ApplicationLifetimes;
using Avalonia.Layout;
using Avalonia.Media;
using Avalonia.Themes.Fluent;
using Avalonia.Threading;
using esegece.sgcUICore;
using esegece.sgcWizard;

        private readonly TsgcAvaloniaWizardPage pgWelcome;
        private readonly TsgcAvaloniaWizardPage pgAccount;
        private readonly TsgcAvaloniaWizardPage pgOptions;
        private void WizardSummaryEdit(object Sender, object aPage, ref bool aAllow)
        {
            // the Edit link of a group of the summary; aAllow false keeps the summary
            FSummaryEdits++;
            DoLog("Summary edit: " + ((TsgcAvaloniaWizardPage)aPage).Caption);
        }

        private string DoSummaryValue(TsgcAvaloniaWizardPage aPage, string aCaption)
        {
            TsgcWizardSummaryModel oModel = Wizard.SummaryPage.Summary.Model;
            int i = oModel.IndexOfPage(aPage.PageIndex);
            if (i < 0)
                return null;
            int j = oModel[i].Items.IndexOf(aCaption);
            return j < 0 ? null : oModel[i].Items.Values[j];
        }
```
