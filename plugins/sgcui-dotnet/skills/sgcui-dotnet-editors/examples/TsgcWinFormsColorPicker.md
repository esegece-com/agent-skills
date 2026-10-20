# TsgcWinFormsColorPicker - Example

From the shipped demo `Grid\Editing\Program.cs`, trimmed to the parts that touch
`TsgcWinFormsColorPicker`. Open the demo for the whole program.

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
