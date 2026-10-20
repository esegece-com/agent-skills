# TsgcWinFormsSpinEdit - Example

From the shipped demo `Grid\Editing\Program.cs`, trimmed to the parts that touch
`TsgcWinFormsSpinEdit`. Open the demo for the whole program.

```csharp
using System;
using System.Collections.Generic;
using System.Drawing;
using System.Drawing.Imaging;
using System.Globalization;
using System.IO;
using System.Runtime.InteropServices;
using System.Threading.Tasks;
using System.Windows.Forms;
using esegece.sgcGrid;
using esegece.sgcUICore;
using esegece.sgcEditors;

        private void DoTestBasics()
        {
            int vRow = 2;
            DoCheck("the grid is editable", !Grid.ReadOnly);
            DoCheck("the Code column cannot be edited", !Grid.StartEdit(vRow, DoCol("code")));
            // a negative quantity is rejected by OnValidate
            DoCheck("StartEdit opens a spin edit on Qty (gdtInteger, gedAuto)", Grid.StartEdit(vRow, DoCol("qty")) &&
                (Grid.Editor is TsgcWinFormsSpinEdit));
            if (Grid.Editor is TsgcWinFormsSpinEdit)
                ((TsgcWinFormsSpinEdit)Grid.Editor).Value = -5;
            DoCheck("CommitEdit of -5 fails", !Grid.CommitEdit());
            DoCheck("OnValidate rejected it and the editor stays open", (FRejected == 1) && Grid.EditorActive);
            Grid.CancelEdit();
            DoCheck("CancelEdit closes the editor", !Grid.EditorActive);
            // a text that is not a number raises OnEditError
            DoCheck("StartEdit opens a text editor on Price (gdtCurrency)", Grid.StartEdit(vRow, DoCol("price")) &&
                (Grid.Editor is TextBox));
            if (Grid.Editor is TextBox)
                ((TextBox)Grid.Editor).Text = "abc";
            DoCheck("CommitEdit of abc fails", !Grid.CommitEdit());
            DoCheck("OnEditError reported it", FErrors == 1);
            Grid.CancelEdit();
            // a valid quantity is written
            Grid.StartEdit(vRow, DoCol("qty"));
            if (Grid.Editor is TsgcWinFormsSpinEdit)
                ((TsgcWinFormsSpinEdit)Grid.Editor).Value = 42;
            DoCheck("CommitEdit of 42 succeeds", Grid.CommitEdit());
            DoCheck("the cell holds the integer 42", (AsLong(DoValue(vRow, "qty")) == 42) && IsWhole(DoValue(vRow, "qty")));
            DoCheck("OnEdited fired once", FEdited == 1);
            // the pick list column is edited with a combo box
            DoCheck("StartEdit opens a combo box on Category", Grid.StartEdit(vRow, DoCol("category")) &&
                (Grid.Editor is ComboBox));
            if (Grid.Editor is ComboBox)
            {
                DoCheck("the combo box lists the PickList",
                    ((ComboBox)Grid.Editor).Items.Count == Grid.Columns[DoCol("category")].PickList.Count);
                ((ComboBox)Grid.Editor).Text = "Support";
            }
            DoCheck("CommitEdit of the pick list value succeeds", Grid.CommitEdit());
            DoCheck("the cell holds Support", DoText(vRow, "category") == "Support");
            // a boolean cell is toggled by StartEdit, without an editor
            bool vOld = Convert.ToBoolean(DoValue(vRow, "instock"));
            Grid.StartEdit(vRow, DoCol("instock"));
            DoCheck("StartEdit toggles the boolean cell",
                (Convert.ToBoolean(DoValue(vRow, "instock")) == !vOld) && !Grid.EditorActive);
            DoCheck("OnEdited fired for every accepted change", FEdited == 3);
        }

        private void DoTestEditors()
        {
            int vRow = 4;
            // each EditorKind opens its sgcEditors class
            DoCheck("Date (gedAuto, date format) opens TsgcWinFormsDatePicker",
                DoOpens(vRow, "date", typeof(TsgcWinFormsDatePicker)));
            DoCheck("Time (gedAuto, time format) opens TsgcWinFormsTimePicker",
                DoOpens(vRow, "time", typeof(TsgcWinFormsTimePicker)));
            DoCheck("Updated (gedAuto, date and time) opens TsgcWinFormsDateTimePicker",
                DoOpens(vRow, "updated", typeof(TsgcWinFormsDateTimePicker)));
            DoCheck("Qty (gedAuto, integer) opens TsgcWinFormsSpinEdit",
                DoOpens(vRow, "qty", typeof(TsgcWinFormsSpinEdit)));
            DoCheck("Color (gedColor) opens TsgcWinFormsColorPicker",
                DoOpens(vRow, "color", typeof(TsgcWinFormsColorPicker)));
            DoCheck("Tags (gedToken) opens TsgcWinFormsTokenEdit",
                DoOpens(vRow, "tags", typeof(TsgcWinFormsTokenEdit)));
            DoCheck("Category (PickList) opens the combo box", DoOpens(vRow, "category", typeof(ComboBox)));
            DoCheck("Price (gedAuto, currency) opens the text editor", DoOpens(vRow, "price", typeof(TextBox)));
            // values written by the pickers keep the column type
            int vEdited = FEdited;
            DateTime vDate = new DateTime(2026, 12, 24);
            Grid.StartEdit(vRow, DoCol("date"));
            if (Grid.Editor is TsgcWinFormsDatePicker)
                ((TsgcWinFormsDatePicker)Grid.Editor).Date = vDate.ToOADate();
            DoCheck("the date picker writes 2026-12-24 as a date", Grid.CommitEdit() &&
                (DoValue(vRow, "date") is DateTime) && (((DateTime)DoValue(vRow, "date")).Date == vDate));
            Grid.StartEdit(vRow, DoCol("tags"));
            if (Grid.Editor is TsgcWinFormsTokenEdit)
            {
                TsgcEditorStrings oTokens = new TsgcEditorStrings();
                oTokens.Add("alpha");
                oTokens.Add("beta");
                ((TsgcWinFormsTokenEdit)Grid.Editor).Tokens = oTokens;
            }
            DoCheck("the token edit writes the tags joined with commas", Grid.CommitEdit() &&
                (DoText(vRow, "tags") == "alpha, beta"));
            DoCheck("OnEdited fired for both", FEdited == vEdited + 2);
        }
```
