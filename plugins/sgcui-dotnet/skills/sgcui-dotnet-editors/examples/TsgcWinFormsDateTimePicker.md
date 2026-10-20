# TsgcWinFormsDateTimePicker - Example

From the shipped demo `Suite\Fleet\FltWizardShipment.cs`, trimmed to the parts that touch
`TsgcWinFormsDateTimePicker`. Open the demo for the whole program.

```csharp
using System;
using System.Collections.Generic;
using System.Drawing;
using System.Runtime.InteropServices;
using System.Windows.Forms;
using esegece.sgcEditors;
using esegece.sgcMaps;
using esegece.sgcMaps.Rendering;
using esegece.sgcMaps.WinForms;
using esegece.sgcUICore;
using esegece.sgcWizard;
using sgcUIDemo;
using Label = System.Windows.Forms.Label;

        private TsgcWinFormsDateTimePicker FPickup;
        private TsgcWinFormsDateTimePicker FWinFrom;
        private TsgcWinFormsDateTimePicker FWinTo;
        private TsgcWinFormsDateTimePicker DoPicker(Control aParent, int aTop, double aValue)
        {
            TsgcWinFormsDateTimePicker vResult = new TsgcWinFormsDateTimePicker();
            vResult.SetBounds(CS_FIELD, aTop, CS_WIDTH, 30);
            vResult.DisplayFormat = "ddd d mmm yyyy  hh:nn";
            vResult.ListInterval = 30;
            vResult.FormatSettings = new TsgcEditorFormatSettings();
            vResult.DateTime = aValue;
            vResult.OnChange = (s) => OnFieldChange(s);
            aParent.Controls.Add(vResult);
            return vResult;
        }
```
