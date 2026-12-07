# TsgcWinFormsTaskDialogEdit - Example

From the shipped demo `Navigation\Dialogs\MainForm.cs`, trimmed to the parts that touch
`TsgcWinFormsTaskDialogEdit`. Open the demo for the whole program.

```csharp
using System;
using System.Collections.Generic;
using System.Drawing;
using System.IO;
using System.Threading.Tasks;
using System.Windows.Forms;
using esegece.sgcNavigation;
using esegece.sgcUICore;

        private static void DoTypeInputs(Control aParent, string[] aValues)
        {
            foreach (Control oControl in aParent.Controls)
            {
                TsgcWinFormsTaskDialogEdit oEdit = oControl as TsgcWinFormsTaskDialogEdit;
                if ((oEdit != null) && (oEdit.InputIndex < aValues.Length))
                    oEdit.Text = aValues[oEdit.InputIndex];
                DoTypeInputs(oControl, aValues);
            }
        }
```
