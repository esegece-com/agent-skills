# TsgcWinFormsCurrencyEdit - Example

From the shipped demo `Editors\Validation\Program.cs`, trimmed to the parts that touch
`TsgcWinFormsCurrencyEdit`. Open the demo for the whole program.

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

        private TsgcWinFormsCurrencyEdit curBudget;
        private void DoCreateForm()
        {
            pnlForm = new Panel { Location = new Point(0, 0), Size = new Size(600, 600) };
            Controls.Add(pnlForm);
            // standard WinForms controls on the left
            edtName = DoAdd("Name", new TextBox { Name = "edtName" }, 16, 12, 240, 23);
            edtEmail = DoAdd("E-mail", new TextBox { Name = "edtEmail" }, 16, 62, 240, 23);
            edtConfirm = DoAdd("Confirm e-mail", new TextBox { Name = "edtConfirm" }, 16, 112, 240, 23);
            edtCode = DoAdd("Code (ABC-1234)", new TextBox { Name = "edtCode" }, 16, 162, 240, 23);
            cboPlan = DoAdd("Plan", new ComboBox { Name = "cboPlan", DropDownStyle = ComboBoxStyle.DropDownList }, 16, 212,
                240, 23);
            cboPlan.Items.AddRange(new object[] { "Basic", "Pro", "Enterprise" });
            dtpStart = DoAdd("Start date", new DateTimePicker { Name = "dtpStart", Format = DateTimePickerFormat.Short,
                ShowCheckBox = true }, 16, 262, 240, 23);
            dtpStart.Value = new DateTime(2026, 11, 2);
            dtpStart.Checked = false;
            chkTerms = DoAdd("", new CheckBox { Name = "chkTerms", Text = "I accept the terms" }, 16, 302, 240, 23);

            // sgcEditors controls on the right
            btnUser = DoAdd("User name", new TsgcWinFormsButtonEdit { Name = "btnUser" }, 300, 12, 260, 28);
            btnUser.TextHint = "Pick a user name, then Check";
            btnUser.Buttons.Add(new TsgcEditorButton { Kind = TsgcEditorButtonKind.ebkText, Caption = "Check", Width = 56,
                Hint = "Ask the server whether the name is free" });
            btnUser.OnButtonClick = (s, aButton) => DoCheckUser();
            mskPhone = DoAdd("Phone", new TsgcWinFormsMaskEdit { Name = "mskPhone" }, 300, 66, 260, 28);
            mskPhone.EditMask = "(999) 000-0000";
            spnSeats = DoAdd("Seats", new TsgcWinFormsSpinEdit { Name = "spnSeats" }, 300, 120, 260, 28);
            spnSeats.MinValue = 0;
            spnSeats.MaxValue = 50;
            spnSeats.Value = 2;
            curBudget = DoAdd("Budget", new TsgcWinFormsCurrencyEdit { Name = "curBudget" }, 300, 174, 260, 28);
            curBudget.Decimals = 2;
            curBudget.CurrencySymbol = "$";
            curBudget.Value = 500m;
            lkpCountry = DoAdd("Country", new TsgcWinFormsLookupEdit { Name = "lkpCountry" }, 300, 228, 260, 28);
            foreach (string vRow in new[] { "DE|Germany", "ES|Spain", "FR|France", "IT|Italy", "GB|United Kingdom",
                "US|United States" })
                lkpCountry.Items.Add(vRow);
            lkpCountry.DisplayColumn = 1;
            memComments = DoAdd("Comments", new TsgcWinFormsMemo { Name = "memComments" }, 300, 282, 260, 80);
            memComments.ShowCounter = true;
            memComments.MaxLength = 200;
        }
```
