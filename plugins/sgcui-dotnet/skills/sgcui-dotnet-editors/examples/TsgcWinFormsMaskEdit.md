# TsgcWinFormsMaskEdit - Example

From the shipped demo `Editors\Gallery\Program.cs`, trimmed to the parts that touch
`TsgcWinFormsMaskEdit`. Open the demo for the whole program.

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

        private TsgcWinFormsMaskEdit mskPhone;
        private TsgcWinFormsMaskEdit mskPostal;
        private void DoCreateTextEditors()
        {
            int vTop = 12;
            // a button edit with two buttons of its own: an ellipsis (F2) and a text button
            edtFolder = new TsgcWinFormsButtonEdit();
            edtFolder.TextHint = "Pick a folder";
            edtFolder.Buttons.Add(new TsgcEditorButton { Kind = TsgcEditorButtonKind.ebkEllipsis,
                Hint = "Browse for a folder", ShortCut = 113 });
            edtFolder.Buttons.Add(new TsgcEditorButton { Kind = TsgcEditorButtonKind.ebkText, Caption = "Open",
                Width = 48 });
            DoAddRow("Folder", edtFolder, ref vTop, 28, 700);
            // a search edit: a search after a typing pause or on Enter, a history drop-down
            srcFind = new TsgcWinFormsSearchEdit();
            srcFind.TextHint = "Search the catalogue";
            foreach (string vItem in new[] { "calendar", "currency", "lookup" })
                srcFind.History.Add(vItem);
            DoAddRow("Search", srcFind, ref vTop, 28, 700);
            // masked edits: the .NET MaskedTextBox syntax by default, the Delphi EditMask syntax on request
            mskPhone = new TsgcWinFormsMaskEdit();
            mskPhone.EditMask = "(999) 000-0000";
            DoAddRow("Phone (.NET mask)", mskPhone, ref vTop, 28, 700);
            mskPostal = new TsgcWinFormsMaskEdit();
            mskPostal.MaskSyntax = TsgcEditorMaskSyntax.emxDelphi;
            mskPostal.EditMask = "00000-9999;1;_";
            DoAddRow("ZIP (Delphi mask)", mskPostal, ref vTop, 28, 700);
            // a currency edit: the full format when idle, a grouped number while typing
            curPrice = new TsgcWinFormsCurrencyEdit();
            curPrice.Decimals = 2;
            curPrice.CurrencySymbol = "$";
            curPrice.AllowNegative = false;
            curPrice.Value = 1249.5m;
            DoAddRow("Price", curPrice, ref vTop, 28, 700);
            // a lookup edit: four columns with a header row, the key in the first, the country shown
            lkpCountry = new TsgcWinFormsLookupEdit();
            foreach (string vRow in new[] { "DE|Germany|Berlin|EUR", "ES|Spain|Madrid|EUR", "FR|France|Paris|EUR",
                "IT|Italy|Rome|EUR", "JP|Japan|Tokyo|JPY", "CH|Switzerland|Bern|CHF", "GB|United Kingdom|London|GBP",
                "US|United States|Washington|USD" })
                lkpCountry.Items.Add(vRow);
            lkpCountry.Columns.Add(new TsgcLookupColumn { Title = "Code", Width = 50 });
            lkpCountry.Columns.Add(new TsgcLookupColumn { Title = "Country", Width = 130 });
            lkpCountry.Columns.Add(new TsgcLookupColumn { Title = "Capital", Width = 100 });
            lkpCountry.Columns.Add(new TsgcLookupColumn { Title = "Currency", Width = 70,
                Alignment = TsgcEditorAlignment.ealCenter });
            lkpCountry.KeyColumn = 0;
            lkpCountry.DisplayColumn = 1;
            lkpCountry.ShowHeader = true;
            lkpCountry.KeyValue = "ES";
            DoAddRow("Country", lkpCountry, ref vTop, 28, 700);
            // a memo with a character counter that grows with its lines
            memNotes = new TsgcWinFormsMemo();
            memNotes.ShowCounter = true;
            memNotes.MaxLength = 200;
            memNotes.TextHint = "Notes about the order";
            memNotes.MinLines = 3;
            memNotes.MaxLines = 8;
            memNotes.AutoHeight = true;
            DoAddRow("Notes", memNotes, ref vTop, 90, 700);
            DoCreateRadioGroup(ref vTop);

            edtFolder.OnButtonClick = (s, aButton) =>
            {
                DoLog("button OnButtonClick: " + (aButton.Kind == TsgcEditorButtonKind.ebkText ? aButton.Caption :
                    "Browse"));
                if (aButton.Kind == TsgcEditorButtonKind.ebkEllipsis)
                    edtFolder.Text = @"C:\Projects\sgcUI";
            };
            edtFolder.OnChange = s => DoLog("button edit OnChange: " + edtFolder.Text);
            srcFind.OnSearch = (s, aText) => DoLog("search OnSearch: " + (aText == "" ? "(cleared)" : aText));
            mskPhone.OnChange = s => DoLog("phone OnChange: " + mskPhone.Text);
            mskPostal.OnChange = s => DoLog("ZIP OnChange: " + mskPostal.Text);
            curPrice.OnChange = s => DoLog("currency OnChange: " + curPrice.Value.ToString(CultureInfo.InvariantCulture));
            lkpCountry.OnChange = s => DoLog("lookup OnChange: " + lkpCountry.KeyValue + " " + lkpCountry.Text);
            lkpCountry.OnDropDown = s => DoLog("lookup OnDropDown");
            lkpCountry.OnCloseUp = s => DoLog("lookup OnCloseUp");
            memNotes.OnChange = s => DoLog("memo OnChange: " + memNotes.Text.Length + " characters");
        }
```
