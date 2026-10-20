# TsgcWinFormsGridEdit - Example

From the shipped demo `Grid\FilterAndFind\Program.cs`, trimmed to the parts that touch
`TsgcWinFormsGridEdit`. Open the demo for the whole program.

```csharp
using System;
using System.Collections.Generic;
using System.Diagnostics;
using System.Drawing;
using System.IO;
using System.Runtime.InteropServices;
using System.Threading.Tasks;
using System.Windows.Forms;
using esegece.sgcGrid;
using esegece.sgcUICore;
using FilterAndFindDemo;

        private TsgcWinFormsGridEdit DoInput()
        {
            // the text box of the filter row and of the find panel is a child of the grid
            foreach (Control oControl in Grid.Controls)
                if ((oControl is TsgcWinFormsGridEdit) && oControl.Visible)
                    return (TsgcWinFormsGridEdit)oControl;
            return null;
        }

        void IFilterAndFindHost.InputText(string aText)
        {
            TsgcWinFormsGridEdit oInput = DoInput();
            if (oInput != null)
                oInput.Text = aText;
        }

        void IFilterAndFindHost.InputEnter()
        {
            TsgcWinFormsGridEdit oInput = DoInput();
            if (oInput != null)
                DoPostKey(oInput, Keys.Enter);
        }
```
