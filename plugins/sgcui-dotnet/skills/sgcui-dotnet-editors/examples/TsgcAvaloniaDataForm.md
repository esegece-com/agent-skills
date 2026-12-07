# TsgcAvaloniaDataForm - Example

From the shipped demo `Editors\DataFormAvalonia\MainWindow.axaml.cs`, trimmed to the parts that touch
`TsgcAvaloniaDataForm`. Open the demo for the whole program.

```csharp
using System;
using System.Collections.Generic;
using System.Data;
using System.Net.Http;
using System.Net.Http.Headers;
using System.Text;
using System.Text.Json;
using System.Threading;
using System.Threading.Tasks;
using Avalonia;
using Avalonia.Controls;
using Avalonia.Interactivity;
using Avalonia.Media;
using Avalonia.Styling;
using Avalonia.Threading;
using esegece.sgcEditors;
using esegece.sgcUICore;

        private TsgcAvaloniaDataForm dfTable;
        private TsgcAvaloniaDataForm dfObjects;
        private void DoCreateDataForms()
        {
#if SGC_COMMUNITY
            const string CS_NOTE = "The data form generator, its validation rules and Smart Paste are in the " +
                "Registered edition of sgcEditors. The layout control on the first page is in every edition.";
            scrTable.Content = new TextBlock { Text = CS_NOTE, TextWrapping = TextWrapping.Wrap, Margin = new Thickness(8) };
            scrObjects.Content = new TextBlock { Text = CS_NOTE, TextWrapping = TextWrapping.Wrap, Margin = new Thickness(8) };
#else
            // a form generated from a DataTable: AutoGenerate builds one field per column
            FCustomers = TDemoData.Customers();
            dfTable = new TsgcAvaloniaDataForm { Name = "dfTable", CaptionWidth = 100, UseRuleBasedFallback = true };
            dfTable.DataSource = FCustomers;
            // a few field properties the columns cannot give: kinds, rules, groups and tabs
            foreach (TsgcDataFormField oField in dfTable.Fields)
                oField.Group = "Company";
            DoField(dfTable, "Email").Kind = TsgcDataFormFieldKind.edfEmail;
            TsgcDataFormField oPhone = DoField(dfTable, "Phone");
            oPhone.Kind = TsgcDataFormFieldKind.edfMask;
            oPhone.EditMask = "(999) 000-0000";
            TsgcDataFormField oCountry = DoField(dfTable, "Country");
            oCountry.Kind = TsgcDataFormFieldKind.edfChoice;
            oCountry.Options = new System.Collections.ObjectModel.Collection<string>(TDemoData.Countries);
            TsgcDataFormField oCredit = DoField(dfTable, "CreditLimit");
            oCredit.MinValue = "0";
            oCredit.MaxValue = "50000";
            oCredit.HelpText = "Between 0 and 50000.";
            DoField(dfTable, "Rating").Kind = TsgcDataFormFieldKind.edfRating;
            foreach (string vName in new[] { "Country", "Since", "CreditLimit", "Rating", "Active" })
            {
                DoField(dfTable, vName).Group = "";
                DoField(dfTable, vName).Tab = "Account";
            }
            TsgcDataFormField oNotes = DoField(dfTable, "Notes");
            oNotes.Kind = TsgcDataFormFieldKind.edfMemo;
            oNotes.Group = "";
            oNotes.Tab = "Notes";
            dfTable.RebuildEditors();
            dfTable.AfterAction += (s, e) => DoStatus(DoPosition(dfTable));
            dfTable.SmartPasteDone += (s, e) => DoPasteDone(dfTable);
            scrTable.Content = dfTable;

            // a form generated from a list of objects through reflection
            FContacts = TDemoData.Contacts();
            dfObjects = new TsgcAvaloniaDataForm { Name = "dfObjects", CaptionWidth = 100, UseRuleBasedFallback = true };
            dfObjects.DataSource = FContacts;
            dfObjects.AfterAction += (s, e) => DoStatus(DoPosition(dfObjects));
            dfObjects.SmartPasteDone += (s, e) => DoPasteDone(dfObjects);
            scrObjects.Content = dfObjects;
#endif
        }

        private static TsgcDataFormField DoField(TsgcAvaloniaDataForm aForm, string aDataMember)
        {
            return aForm.Fields.FindField(aDataMember);
        }

        private static string DoPosition(TsgcAvaloniaDataForm aForm)
        {
            TsgcDataFormBinder oBinder = aForm.Binder;
            if (oBinder.Count == 0)
                return "No records";
            return string.Format("Record {0} of {1}{2}", oBinder.Position + 1, oBinder.Count,
                oBinder.IsNew ? " (new)" : oBinder.Editing ? " (editing)" : "");
        }

        private static int DoAIFilledCount(TsgcAvaloniaDataForm aForm)
        {
            int vResult = 0;
            foreach (TsgcDataFormField oField in aForm.Fields)
                if (oField.AIFilled)
                    vResult++;
            return vResult;
        }

        private void DoPasteDone(TsgcAvaloniaDataForm aForm)
        {
            string vError = aForm.SmartPasteHelper.LastError;
            lblPaste.Text = string.Format("Smart Paste filled {0} fields.", DoAIFilledCount(aForm)) +
                (string.IsNullOrEmpty(vError) ? "" : " " + vError);
            DoStatus(DoPosition(aForm));
        }

        private TsgcAvaloniaDataForm DoActiveForm()
        {
            if (tabPages.SelectedIndex == 1)
                return dfTable;
            if (tabPages.SelectedIndex == 2)
                return dfObjects;
            return null;
        }

        private void PageChanged(object sender, SelectionChangedEventArgs e)
        {
            if (pnlPaste == null)
                return;
            DoUpdatePastePanel();
#if !SGC_COMMUNITY
            TsgcAvaloniaDataForm oForm = DoActiveForm();
            if (oForm != null)
                DoStatus(DoPosition(oForm));
#endif
        }

        private async void PasteClick(object sender, RoutedEventArgs e)
        {
#if !SGC_COMMUNITY
            TsgcAvaloniaDataForm oForm = DoActiveForm();
            if (oForm == null)
                return;
            string vText = memPaste.Text ?? "";
            if (vText.Trim() == "")
            {
                lblPaste.Text = "Type or paste a text first.";
                return;
            }
            lblPaste.Text = "Reading the text...";
            btnPaste.IsEnabled = false;
            try
            {
                await oForm.SmartPasteAsync(vText);
            }
            finally
            {
                btnPaste.IsEnabled = true;
            }
#endif
        }

        private void UndoClick(object sender, RoutedEventArgs e)
        {
#if !SGC_COMMUNITY
            TsgcAvaloniaDataForm oForm = DoActiveForm();
            if (oForm != null)
                lblPaste.Text = oForm.SmartPasteUndo() ? "Smart Paste undone." : "Nothing to undo.";
#endif
        }
```
