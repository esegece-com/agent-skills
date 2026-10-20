# TsgcWinFormsValidator - Example

From the shipped demo `Editors\Validation\Program.cs`, trimmed to the parts that touch
`TsgcWinFormsValidator`. Open the demo for the whole program.

```csharp
using System;
using System.Collections.Generic;
using System.Drawing;
using System.Drawing.Imaging;
using System.Globalization;
using System.IO;
using System.Windows.Forms;
using esegece.sgcEditors;
using esegece.sgcUICore;

        private TsgcWinFormsValidator Validator;
        private void DoCreateValidator()
        {
            Validator = new TsgcWinFormsValidator { Container = pnlForm };
            DoAddRule(edtName, TsgcUIValidationRuleKind.uvrRequired);
            TsgcWinFormsValidationRule oRule = DoAddRule(edtName, TsgcUIValidationRuleKind.uvrLength);
            oRule.MinLength = 2;
            oRule.MaxLength = 40;
            DoAddRule(edtEmail, TsgcUIValidationRuleKind.uvrRequired);
            DoAddRule(edtEmail, TsgcUIValidationRuleKind.uvrEmail);
            // compare with another control: the confirmation must equal the e-mail
            oRule = DoAddRule(edtConfirm, TsgcUIValidationRuleKind.uvrCompare);
            oRule.CompareControl = edtEmail;
            oRule.CompareOperator = TsgcUIValidationCompare.uvcEqual;
            oRule.ErrorMessage = "%s must match the e-mail.";
            // a pattern, matched against the whole value
            oRule = DoAddRule(edtCode, TsgcUIValidationRuleKind.uvrRegex);
            oRule.Pattern = @"[A-Z]{3}-\d{4}";
            oRule.CaseSensitive = true;
            oRule.ErrorMessage = "%s must look like ABC-1234.";
            DoAddRule(cboPlan, TsgcUIValidationRuleKind.uvrRequired);
            // a date range: the values are ISO dates
            oRule = DoAddRule(dtpStart, TsgcUIValidationRuleKind.uvrRange);
            oRule.MinValue = "2026-10-14";
            oRule.MaxValue = "2026-12-31";
            // a check box is required when it is ticked
            oRule = DoAddRule(chkTerms, TsgcUIValidationRuleKind.uvrRequired);
            oRule.ErrorMessage = "Accept the terms to continue.";
            DoAddRule(btnUser, TsgcUIValidationRuleKind.uvrRequired);
            // the masked edit adds its own check: an incomplete phone is invalid
            DoAddRule(mskPhone, TsgcUIValidationRuleKind.uvrRequired);
            oRule = DoAddRule(spnSeats, TsgcUIValidationRuleKind.uvrRange);
            oRule.MinValue = "2";
            oRule.MaxValue = "20";
            // a custom rule, answered in OnValidateRule
            oRule = DoAddRule(spnSeats, TsgcUIValidationRuleKind.uvrCustom);
            oRule.ErrorMessage = "%s are sold in pairs.";
            oRule = DoAddRule(curBudget, TsgcUIValidationRuleKind.uvrRange);
            oRule.MinValue = "100";
            oRule.MaxValue = "10000";
            DoAddRule(lkpCountry, TsgcUIValidationRuleKind.uvrRequired);
            oRule = DoAddRule(memComments, TsgcUIValidationRuleKind.uvrLength);
            oRule.MinLength = 10;
            oRule.MaxLength = 200;

            Validator.OnValidateRule += ValidatorValidateRule;
            Validator.OnErrorChange += (s, aControl, aMessage) =>
                DoLog("OnErrorChange: " + ((Control)aControl).Name + ": " + (aMessage == "" ? "(cleared)" : aMessage));
            Validator.OnValidated += (s, aValid) => DoLog("OnValidated: " + (aValid ? "valid" : "invalid"));
            FormClosed += (s, e) => Validator.Dispose();
        }
```
