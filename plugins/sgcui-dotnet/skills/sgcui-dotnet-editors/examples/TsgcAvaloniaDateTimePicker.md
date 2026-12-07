# TsgcAvaloniaDateTimePicker - Example

From the shipped demo `Editors\DataFormAvalonia\SelfCheck.cs`, trimmed to the parts that touch
`TsgcAvaloniaDateTimePicker`. Open the demo for the whole program.

```csharp
using System;
using System.Collections.Generic;
using System.Data;
using System.Diagnostics;
using System.IO;
using System.Threading;
using Avalonia;
using Avalonia.Controls;
using Avalonia.Controls.ApplicationLifetimes;
using Avalonia.Interactivity;
using Avalonia.Media;
using Avalonia.Media.Imaging;
using Avalonia.Threading;
using esegece.sgcEditors;
using esegece.sgcUICore;

        private void DoRunTableTest()
        {
            tabPages.SelectedIndex = 1;
            DoIdle();
            TsgcAvaloniaDataForm oForm = dfTable;
            DoCheck("the DataTable form has one field per column", oForm.Fields.Count == FCustomers.Columns.Count);
            DoCheck("the editors follow the column kinds",
                (oForm.EditorOf("Company") is TsgcAvaloniaButtonEdit) &&
                (oForm.EditorOf("Phone") is TsgcAvaloniaMaskEdit) &&
                (oForm.EditorOf("Country") is TsgcAvaloniaLookupEdit) &&
                (oForm.EditorOf("Since") is TsgcAvaloniaDateTimePicker || oForm.EditorOf("Since") is TsgcAvaloniaDatePicker) &&
                (oForm.EditorOf("CreditLimit") is TsgcAvaloniaCurrencyEdit) &&
                (oForm.EditorOf("Rating") is TsgcAvaloniaRating) &&
                (oForm.EditorOf("Active") is CheckBox) &&
                (oForm.EditorOf("Notes") is TsgcAvaloniaMemo));
            DoCheck("the auto increment key is read only", oForm.Fields.FindField("Id").ReadOnly);
            DoCheck("the company is required (AllowDBNull false)", oForm.Fields.FindField("Company").Required);
            DoCheck("the account fields are on a tab", oForm.FindItem("df_CreditLimit") != null &&
                oForm.FindItem("df_CreditLimit").Parent != null &&
                oForm.FindItem("df_CreditLimit").Parent.Parent != null &&
                oForm.FindItem("df_CreditLimit").Parent.Parent.Kind == TsgcLayoutItemKind.elkTabs);
            DoCheckText("the first record is loaded", DoValue(oForm, "Company"), "Contoso Ltd");
            DoCheckText("the column caption is used", oForm.FindItem("df_CreditLimit").Caption, "Credit limit");

            // the navigator
            DoClick(oForm.NavigatorButton(TsgcDataFormAction.edaNext));
            DoCheckText("Next moves to the second record", DoValue(oForm, "Company"), "Fabrikam Inc");
            oForm.RunAction(TsgcDataFormAction.edaLast);
            DoCheck("Last moves to the third record", oForm.Binder.Position == 2);
            oForm.RunAction(TsgcDataFormAction.edaFirst);
            DoCheck("First moves back", oForm.Binder.Position == 0);

            // edit and post, cancel
            ((TsgcAvaloniaButtonEdit)oForm.EditorOf("Contact")).Text = "Ann Lee Smith";
            DoCheck("an editor change starts the edit", oForm.Binder.Editing);
            DoCheck("while editing Post, Cancel and Smart Paste run, Next does not",
                oForm.CanRunAction(TsgcDataFormAction.edaPost) && oForm.CanRunAction(TsgcDataFormAction.edaCancel) &&
                oForm.CanRunAction(TsgcDataFormAction.edaSmartPaste) && !oForm.CanRunAction(TsgcDataFormAction.edaNext));
            DoCheck("Post saves the edit", oForm.RunAction(TsgcDataFormAction.edaPost));
            DoCheckText("the row has the new value", (string)FCustomers.Rows[0]["Contact"], "Ann Lee Smith");

            // new record: the required company blocks Post
            DoCheck("New appends a record", oForm.RunAction(TsgcDataFormAction.edaNew) && oForm.Binder.IsNew);
            DoCheck("Post is blocked while the company is empty", !oForm.RunAction(TsgcDataFormAction.edaPost));
            string vError = oForm.Validator.ErrorOf(oForm.EditorOf("Company")) ?? "";
            DoCheck("the error names the company (\"" + vError + "\")", vError.Contains("Company"));
            DoCheck("the summary is shown", oForm.FindItem("dfSummary").Visible);
            ((TsgcAvaloniaButtonEdit)oForm.EditorOf("Company")).Text = "Wide World Importers";
            // both bounds given: the currency editor itself keeps the value in the range
            ((TsgcAvaloniaCurrencyEdit)oForm.EditorOf("CreditLimit")).Value = 99999m;
            DoCheck("the credit limit editor keeps the range",
                ((TsgcAvaloniaCurrencyEdit)oForm.EditorOf("CreditLimit")).Value <= 50000m);
            ((TsgcAvaloniaCurrencyEdit)oForm.EditorOf("CreditLimit")).Value = 3000m;
            DoCheck("a valid record posts", oForm.RunAction(TsgcDataFormAction.edaPost));
            DoCheck("the table has four rows", FCustomers.Rows.Count == 4);
            DoCheck("the summary hides again", !oForm.FindItem("dfSummary").Visible);
            DataRow oRow = FCustomers.Rows[3];
            DoCheck("the new row has its key and values", (oRow["Id"] is int) &&
                ((string)oRow["Company"] == "Wide World Importers") && ((decimal)oRow["CreditLimit"] == 3000m));
            DoCheck("Delete removes it", oForm.RunAction(TsgcDataFormAction.edaDelete) && (FCustomers.Rows.Count == 3));

            // Smart Paste with no key: the rule based parser, through the panel
            oForm.RunAction(TsgcDataFormAction.edaFirst);
            DoCheck("no provider without a key", oForm.Provider == null);
            DoClick(btnSample);
            DoClick(btnPaste);
            DoWaitPaste(oForm);
            DoCheckText("rule based Smart Paste fills the company", DoValue(oForm, "Company"), "Northwind Traders");
            DoCheckText("and the contact", DoValue(oForm, "Contact"), "Maria Anders");
            DoCheckText("and the e-mail", DoValue(oForm, "Email"), "maria@northwind.example");
            DoCheck("the filled fields are marked AIFilled", oForm.Fields.FindField("Company").AIFilled &&
                oForm.Fields.FindField("Email").AIFilled && !oForm.Fields.FindField("Notes").AIFilled);
            DoCheck("the filled items show the AI badge", oForm.FindItem("df_Company").Badge != "");
            DoClick(btnUndo);
            DoCheckText("Undo restores the record", DoValue(oForm, "Company"), "Contoso Ltd");
            DoCheck("Undo clears the marks", !oForm.Fields.FindField("Company").AIFilled);

            // Smart Paste with a provider (a canned answer in place of a model)
            TsgcUIAIEventProvider oCanned = new TsgcUIAIEventProvider();
            oCanned.OnRequest += (object s, TsgcUIAIRequest aRequest, ref string aAnswer) =>
                aAnswer = "{\"Company\":\"Adventure Works\",\"Country\":\"Portugal\",\"CreditLimit\":\"4200\"}";
            oForm.Provider = oCanned;
            DoCheck("Smart Paste with a provider", oForm.SmartPaste("Adventure Works, Lisbon, credit 4200"));
            DoCheckText("the provider fills the company", DoValue(oForm, "Company"), "Adventure Works");
            DoCheck("and the credit limit", oForm.Fields.FindField("CreditLimit").AIFilled);
            DoCheck("Post writes the pasted values", oForm.RunAction(TsgcDataFormAction.edaPost) &&
                ((string)FCustomers.Rows[0]["Company"] == "Adventure Works") &&
                ((string)FCustomers.Rows[0]["Country"] == "Portugal"));
            DoCheck("Post clears the marks", !oForm.Fields.FindField("Company").AIFilled);
            oForm.Provider = null;

            // a typed key turns the provider on, it is never stored
            edtKey.Text = "sk-test";
            chkUseKey.IsChecked = true;
            DoIdle();
            DoCheck("a typed key with the check box sets the provider", oForm.Provider == FKeyProvider);
            edtKey.Text = "";
            DoIdle();
            DoCheck("an empty key removes it", oForm.Provider == null);
            chkUseKey.IsChecked = false;
        }
```
