# TsgcWpfWizardPage - Example

From the shipped demo `Wizard\OnboardingWpf\MainWindow.xaml.cs`, trimmed to the parts that touch
`TsgcWpfWizardPage`. Open the demo for the whole program.

```csharp
using System;
using System.Collections.Generic;
using System.IO;
using System.Windows;
using System.Windows.Media;
using System.Windows.Threading;
using esegece.sgcUICore;
using esegece.sgcWizard;

        private void WizardSummaryEdit(object Sender, object aPage, ref bool aAllow)
        {
            // the Edit link of a group of the summary; aAllow false keeps the summary
            FSummaryEdits++;
            DoLog("Summary edit: " + ((TsgcWpfWizardPage)aPage).Caption);
        }

        private string DoSummaryValue(TsgcWpfWizardPage aPage, string aCaption)
        {
            TsgcWizardSummaryModel oModel = Wizard.SummaryPage.Summary.Model;
            int i = oModel.IndexOfPage(aPage.PageIndex);
            if (i < 0)
                return null;
            int j = oModel[i].Items.IndexOf(aCaption);
            return j < 0 ? null : oModel[i].Items.Values[j];
        }
```
