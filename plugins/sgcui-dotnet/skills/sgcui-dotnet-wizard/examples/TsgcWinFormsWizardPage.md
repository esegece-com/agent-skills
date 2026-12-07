# TsgcWinFormsWizardPage - Example

From the shipped demo `Wizard\Onboarding\Program.cs`, trimmed to the parts that touch
`TsgcWinFormsWizardPage`. Open the demo for the whole program.

```csharp
using System;
using System.Collections.Generic;
using System.Drawing;
using System.IO;
using System.Windows.Forms;
using esegece.sgcUICore;
using esegece.sgcWizard;

        private readonly TsgcWinFormsWizardPage pgWelcome;
        private readonly TsgcWinFormsWizardPage pgAccount;
        private readonly TsgcWinFormsWizardPage pgOptions;
        private void WizardSummaryEdit(object Sender, object aPage, ref bool aAllow)
        {
            // the Edit link of a group of the summary; aAllow false keeps the summary
            FSummaryEdits++;
            DoLog("Summary edit: " + ((TsgcWinFormsWizardPage)aPage).Caption);
        }

        private string DoSummaryValue(TsgcWinFormsWizardPage aPage, string aCaption)
        {
            TsgcWizardSummaryModel oModel = Wizard.SummaryPage.Summary.Model;
            int i = oModel.IndexOfPage(aPage.PageIndex);
            if (i < 0)
                return null;
            int j = oModel[i].Items.IndexOf(aCaption);
            return j < 0 ? null : oModel[i].Items.Values[j];
        }
```
