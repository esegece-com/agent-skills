# TsgcWpfSearchEdit - Example

From the shipped demo `Editors\GalleryWpf\Program.cs`, trimmed to the parts that touch
`TsgcWpfSearchEdit`. Open the demo for the whole program.

```csharp
using System;
using System.Collections.Generic;
using System.Globalization;
using System.IO;
using System.Threading.Tasks;
using System.Windows;
using System.Windows.Controls;
using System.Windows.Media;
using System.Windows.Media.Imaging;
using System.Windows.Threading;
using esegece.sgcEditors;
using esegece.sgcUICore;

        private void DoCreateNewEditors()
        {
            pnlNewEditors = new TFRMNewEditors { Margin = new Thickness(20, 0, 0, 0), VerticalAlignment = VerticalAlignment.Top };
            Grid.SetColumn(pnlNewEditors, 3);
            Grid.SetRowSpan(pnlNewEditors, grdEditors.RowDefinitions.Count);
            grdEditors.Children.Add(pnlNewEditors);
            FEditors.AddRange(pnlNewEditors.Editors);

            TsgcWpfButtonEdit edtFolder = pnlNewEditors.edtFolder;
            edtFolder.OnButtonClick = (s, aButton) =>
            {
                if (aButton.Kind == TsgcEditorButtonKind.ebkEllipsis)
                {
                    DoLog("button OnButtonClick: Browse");
                    // a real application shows a folder dialog here
                    edtFolder.Text = @"C:\Projects\sgcUI";
                }
                else
                    DoLog("button OnButtonClick: " + aButton.Caption);
            };
            edtFolder.OnChange = s => DoLog("button OnChange: " + edtFolder.Text);
            TsgcWpfSearchEdit srcFind = pnlNewEditors.srcFind;
            srcFind.OnSearch = (s, aText) => DoLog("search OnSearch: " + (aText == "" ? "(cleared)" : aText));
            TsgcWpfMaskEdit mskPhone = pnlNewEditors.mskPhone;
            mskPhone.OnChange = s => DoLog("phone OnChange: " + mskPhone.Text);
            TsgcWpfMaskEdit mskPostal = pnlNewEditors.mskPostal;
            mskPostal.OnChange = s => DoLog("ZIP code OnChange: " + mskPostal.Text);
            TsgcWpfCurrencyEdit curPrice = pnlNewEditors.curPrice;
            curPrice.OnChange = s => DoLog("currency OnChange: " + curPrice.Value.ToString(CultureInfo.InvariantCulture));
            TsgcWpfLookupEdit lkpCountry = pnlNewEditors.lkpCountry;
            lkpCountry.OnChange = s => DoLog("lookup OnChange: " + lkpCountry.KeyValue + " " + lkpCountry.Text);
            lkpCountry.OnDropDown = s => DoLog("lookup OnDropDown");
            lkpCountry.OnCloseUp = s => DoLog("lookup OnCloseUp");
            TsgcWpfMemo memNotes = pnlNewEditors.memNotes;
            memNotes.OnChange = s => DoLog("memo OnChange: " + memNotes.Text.Length + " characters");
            // the check group: the label shows Value in the ValueFormat picked in the combo box
            TsgcWpfCheckGroup chkStatus = pnlNewEditors.chkStatus;
            chkStatus.OnChange = s =>
            {
                DoLog("check group OnChange: " + chkStatus.CheckedCount + " checked");
                DoShowCheckValue();
            };
            pnlNewEditors.cboValueFormat.SelectionChanged += (s, e) =>
            {
                chkStatus.ValueFormat = (TsgcCheckGroupValueFormat)pnlNewEditors.cboValueFormat.SelectedIndex;
                DoShowCheckValue();
                DoLog("ValueFormat: " + chkStatus.ValueFormat);
            };
            DoShowCheckValue();
            // the radio group: the label shows the picked size
            TsgcWpfRadioGroup rdgSize = pnlNewEditors.rdgSize;
            rdgSize.OnChange = s =>
            {
                DoLog("radio group OnChange: " + rdgSize.Value);
                DoShowRadioValue();
            };
            DoShowRadioValue();
        }

        private void DoRunNewEditorsTest()
        {
            TsgcWpfButtonEdit edtFolder = pnlNewEditors.edtFolder;
            DoCheck("the XAML gives the button edit its two buttons", (edtFolder.Buttons.Count == 2) &&
                (edtFolder.Buttons[0].Kind == TsgcEditorButtonKind.ebkEllipsis) && (edtFolder.Buttons[0].ShortCut == 113) &&
                (edtFolder.Buttons[1].Kind == TsgcEditorButtonKind.ebkText) && (edtFolder.Buttons[1].Caption == "Open"));
            DoKey(edtFolder, 113);
            DoCheck("F2 clicks the browse button, which fills the folder",
                FLog.Contains("button OnButtonClick: Browse") && (edtFolder.Text == @"C:\Projects\sgcUI"));
            DoCheck("the new folder is logged", FLog.Contains(@"button OnChange: C:\Projects\sgcUI"));
            edtFolder.ButtonModel.ClickButton(edtFolder.Buttons[1]);
            DoCheck("a click on Open is logged", FLog.Contains("button OnButtonClick: Open"));

            TsgcWpfSearchEdit srcFind = pnlNewEditors.srcFind;
            DoCheck("the search edit starts with three history entries", (srcFind.History.Count == 3) &&
                (srcFind.SearchDelay == 400) && (srcFind.HistoryMax == 8));
            srcFind.Text = "mask";
            srcFind.Search();
            DoCheck("Search fires OnSearch with the text", FLog.Contains("search OnSearch: mask"));

            TsgcWpfMaskEdit mskPhone = pnlNewEditors.mskPhone;
            DoCheck("the phone mask uses the .NET syntax", (mskPhone.MaskSyntax == TsgcEditorMaskSyntax.emxDotNet) &&
                !mskPhone.IsComplete());
            mskPhone.Text = "5552468100";
            DoCheck("ten digits complete the phone mask", mskPhone.IsComplete());
            TsgcWpfMaskEdit mskPostal = pnlNewEditors.mskPostal;
            DoCheck("the ZIP code mask uses the Delphi syntax", mskPostal.MaskSyntax == TsgcEditorMaskSyntax.emxDelphi);
            mskPostal.Text = "12345-6789";
            DoCheck("a full ZIP code completes the Delphi mask", mskPostal.IsComplete());

            TsgcWpfCurrencyEdit curPrice = pnlNewEditors.curPrice;
            DoCheck("the currency edit reads 1249.50 from the XAML", (curPrice.Value == 1249.5m) &&
                (curPrice.Decimals == 2) && (curPrice.CurrencySymbol == "$") && !curPrice.AllowNegative);
            curPrice.Value = 99.99m;
            DoCheck("a new price is logged", FLog.Contains("currency OnChange: 99.99"));

            TsgcWpfLookupEdit lkpCountry = pnlNewEditors.lkpCountry;
            DoCheck("the XAML gives the lookup four columns and the header row", (lkpCountry.Columns.Count == 4) &&
                (lkpCountry.Columns[3].Title == "Currency") && lkpCountry.ShowHeader);
            DoCheck("the lookup starts on Spain", (lkpCountry.KeyValue == "ES") && (lkpCountry.Text == "Spain"));
            lkpCountry.KeyValue = "JP";
            DoCheck("a new key shows its country and is logged", (lkpCountry.Text == "Japan") &&
                FLog.Contains("lookup OnChange: JP Japan"));
            lkpCountry.DropDown();
            DoCheck("DropDown opens the lookup list", lkpCountry.DroppedDown && FLog.Contains("lookup OnDropDown"));
            lkpCountry.CloseUp(false);
            DoCheck("CloseUp closes it", !lkpCountry.DroppedDown && FLog.Contains("lookup OnCloseUp"));

            TsgcWpfMemo memNotes = pnlNewEditors.memNotes;
            memNotes.Text = "Gift wrap\nDeliver after 5 pm\nCall first";
            DoCheck("the memo holds three lines and logs the change", (memNotes.Lines.Length == 3) &&
                FLog.Contains("memo OnChange: " + memNotes.Text.Length + " characters"));
            DoCheck("the memo counter shows the limit", memNotes.ShowCounter && (memNotes.MaxLength == 200));

            // check group: the items of the XAML, the Value in every ValueFormat, a toggle and the label
            TsgcWpfCheckGroup chkStatus = pnlNewEditors.chkStatus;
            ComboBox cboValueFormat = pnlNewEditors.cboValueFormat;
            DoCheck("the XAML gives the check group six items in two columns", (chkStatus.Items.Count == 6) &&
                (chkStatus.Columns == 2) && (chkStatus.Caption == "Show the issues") && !chkStatus.Items[5].Enabled);
            DoCheck("the status items carry colour swatches and ShowCheckAll is on", chkStatus.ShowCheckAll &&
                (chkStatus.Items[0].Color == 0xFF2A78D6) && (chkStatus.Items[5].Color == 0xFF8A8F98));
            DoCheck("cgvfValues writes the values of Open and Review", chkStatus.Value == "open;review"
// ... trimmed
```
