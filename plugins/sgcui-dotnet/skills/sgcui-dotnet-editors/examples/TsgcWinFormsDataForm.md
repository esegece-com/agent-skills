# TsgcWinFormsDataForm - Example

From the shipped demo `Editors\DataFormWinForms\Program.cs`, trimmed to the parts that touch
`TsgcWinFormsDataForm`. Open the demo for the whole program.

```csharp
using System;
using System.Collections.Generic;
using System.Data;
using System.Drawing;
using System.Drawing.Imaging;
using System.IO;
using System.Threading;
using System.Windows.Forms;
using esegece.sgcEditors;
using esegece.sgcUICore;
using DataFormDemo;

        private TsgcWinFormsDataForm dfCustomers;
        private TsgcWinFormsDataForm dfOrders;
        private void DoCreateCustomersPage()
        {
            tblCustomers = TDemoData.NewCustomers();
            tabCustomers.Controls.Add(DoCreatePastePanel());
#if !SGC_COMMUNITY
            dfCustomers = new TsgcWinFormsDataForm { Dock = DockStyle.Fill };
            dfCustomers.DataSource = tblCustomers;
            dfCustomers.Fields.FindField("EMAIL").Kind = TsgcDataFormFieldKind.edfEmail;
            dfCustomers.Fields.FindField("NOTES").Kind = TsgcDataFormFieldKind.edfMemo;
            dfCustomers.Fields.FindField("SINCE").Kind = TsgcDataFormFieldKind.edfDate;
            TsgcDataFormField oAge = dfCustomers.Fields.FindField("AGE");
            oAge.MinValue = "18";
            oAge.MaxValue = "120";
            foreach (string vMember in new string[] { "NAME", "EMAIL", "PHONE" })
                dfCustomers.Fields.FindField(vMember).Group = "Contact";
            foreach (string vMember in new string[] { "AGE", "CREDIT", "SINCE", "ACTIVE", "LEVEL" })
                dfCustomers.Fields.FindField(vMember).Tab = "Account";
            dfCustomers.Fields.FindField("NOTES").Tab = "Notes";
            dfCustomers.RebuildEditors();
            dfCustomers.SmartPasteDone += (s, e) => lblInfo.Text = "Smart Paste filled the fields marked AI. " +
                "Save keeps them, Cancel or Undo puts the record back.";
            tabCustomers.Controls.Add(dfCustomers);
            dfCustomers.BringToFront();
#else
            tabCustomers.Controls.Add(new Label { Dock = DockStyle.Fill, Text = CS_COMMUNITY, Padding = new Padding(12) });
            lblInfo.Text = CS_COMMUNITY;
#endif
        }

        private void DoCreateOrdersPage()
        {
            FOrders = TDemoData.NewOrders();
#if !SGC_COMMUNITY
            dfOrders = new TsgcWinFormsDataForm { Dock = DockStyle.Fill };
            dfOrders.DataSource = FOrders;
            tabOrders.Controls.Add(dfOrders);
#else
            tabOrders.Controls.Add(new Label { Dock = DockStyle.Fill, Text = CS_COMMUNITY, Padding = new Padding(12) });
#endif
        }

        private string DoValue(TsgcWinFormsDataForm aForm, string aMember)
        {
            return aForm.Binder.GetValue(aForm.Fields.FindField(aMember));
        }

        private void DoTestCustomers()
        {
            DoShowPage(tabCustomers);
            TsgcWinFormsDataForm oForm = dfCustomers;
            DoCheck("the form has one field per column", oForm.Fields.Count == tblCustomers.Columns.Count);
            DoCheck("the editors follow the kinds", (oForm.EditorOf("NAME") is TsgcWinFormsButtonEdit) &&
                (oForm.EditorOf("NOTES") is TsgcWinFormsMemo) && (oForm.EditorOf("ACTIVE") is CheckBox) &&
                (oForm.EditorOf("CREDIT") is TsgcWinFormsCurrencyEdit) && (oForm.EditorOf("AGE") is TsgcWinFormsSpinEdit));
            DoCheck("the captions come from the columns", oForm.Fields.FindField("NAME").DisplayCaption == "Full name");
            DoCheck("the first customer is shown", (oForm.Binder.Count == 3) && (oForm.Binder.Position == 0) &&
                (DoValue(oForm, "NAME") == "Ann Lee"));
            oForm.RunAction(TsgcDataFormAction.edaLast);
            DoCheck("Last moves to the third customer", (oForm.Binder.Position == 2) && (DoValue(oForm, "NAME") == "Chen Wei"));
            oForm.RunAction(TsgcDataFormAction.edaPrior);
            DoCheck("Prior moves to the second customer", oForm.Binder.Position == 1);
            oForm.RunAction(TsgcDataFormAction.edaFirst);

            DoCheck("New adds a record", oForm.RunAction(TsgcDataFormAction.edaNew) && oForm.Binder.IsNew);
            DoCheck("while editing only Save, Cancel and Smart Paste run",
                oForm.CanRunAction(TsgcDataFormAction.edaPost) && oForm.CanRunAction(TsgcDataFormAction.edaCancel) &&
                oForm.CanRunAction(TsgcDataFormAction.edaSmartPaste) && !oForm.CanRunAction(TsgcDataFormAction.edaNext));
            DoCheck("the required name blocks Save", !oForm.RunAction(TsgcDataFormAction.edaPost) &&
                (oForm.Validator.ErrorCount >= 1) && oForm.Binder.Editing);
            DoCheck("Smart Paste without a key uses the rule based parser", (oForm.Provider == null) &&
                oForm.UseRuleBasedFallback && oForm.SmartPaste(TDemoData.CS_SAMPLE));
            DoCheck("Smart Paste fills the fields", (DoValue(oForm, "NAME") == "Grace Kim") &&
                (DoValue(oForm, "EMAIL") == "grace.kim@example.com") && (DoValue(oForm, "AGE") == "34") &&
                (DoValue(oForm, "LEVEL") == "Gold") && (DoValue(oForm, "CREDIT") == "2500"));
            DoCheck("Smart Paste marks the fields it filled", oForm.Fields.FindField("NAME").AIFilled &&
                oForm.Fields.FindField("NOTES").AIFilled && !oForm.Fields.FindField("ACTIVE").AIFilled);
            DoCheck("the editor shows the pasted name", oForm.EditorOf("NAME").Text == "Grace Kim");
            DoCheck("Save posts the new customer", oForm.RunAction(TsgcDataFormAction.edaPost) &&
                (oForm.Binder.Count == 4) && !oForm.Binder.Editing && (oForm.Validator.ErrorCount == 0));
            DoCheck("Save clears the AI marks", !oForm.Fields.FindField("NAME").AIFilled);
            DoCheck("the DataTable has the new row", tblCustomers.Select("NAME = 'Grace Kim'").Length == 1);

            oForm.RunAction(TsgcDataFormAction.edaNew);
            oForm.SmartPaste("Full name: Temp\r\nE-mail: not an address");
            DoCheck("the e-mail rule blocks Save", !oForm.RunAction(TsgcDataFormAction.edaPost) &&
                (oForm.Validator.ErrorCount == 1));
            // an age out of the 18..120 range is left out: the editor and the data stay empty
            TsgcDataFormField oAge = oForm.Fields.FindField("AGE");
            IsgcUISmartPasteControl oAgeEditor = (IsgcUISmartPasteControl)oForm.EditorOf("AGE");
            DoCheck("Smart Paste leaves out an age out of range", !oForm.SmartPaste("Age: 12") &&
                (DoValue(oForm, "AGE") == "") && (oAgeEditor.SmartPasteGetValue() == "") && !oAge.AIFilled &&
                oForm.SmartPasteHelper.LastError.Contains(string.Format(sgcUICore_Strings.S_SGC_UI_VALIDATION_RANGE,
                oAge.DisplayCaption, "18", "120")));
            DoCheck("Smart Paste writes an age in range and the editor shows it", oForm.SmartPaste("Age: 45") &&
                (DoValue(oForm, "AGE") == "45") && (oAgeEditor.SmartPasteGetValue() == "45") && oAge.AIFilled);
            DoCheck("Cancel drops the new record",oForm.RunAction(TsgcDataFormAction.edaCancel) &&
                (oForm.Binder.Count == 4));
            oForm.RunAction(TsgcDataFormAction.edaLast);
            DoCheck("Delete removes the current customer", oForm.RunAction(TsgcDataFormAction.edaDelete) &&
                (oForm.Binder.Count == 3));
            chkDark.Checked = true;
            DoPump(10);
            DoCheck("the dark theme reaches the data form", oForm.Theme == TsgcUITheme.utDark);
            chkDark.Checked = false;
            DoPump(10);
            DoCheck("the data form page draws into a PNG", DoSavePNG(null) > 0);
        }

        private void DoTestOrders()
        {
            DoShowPage(tabOrders);
            TsgcWinFormsDataForm oForm = dfOrders;
            DoCheck("the order form reads the properties of TOrder", (oForm.Fields.Count == 6) &&
                (oForm.Fields[0].DataMember == "OrderNo") && (oForm.Fields[0].DisplayCaption == "Order number"));
            DoCheck("the attributes give the kinds", (oForm.EditorOf("Amount") is TsgcWinFormsCurrencyEdit) &&
                (oForm.EditorOf("Gift") is CheckBox) && (oForm.Fields.FindField("OrderNo").Required));
            DoCheck("the list has three orders", (oF
// ... trimmed
```
