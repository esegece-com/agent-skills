# TsgcWinFormsGridFilterPopup - Example

From the shipped demo `Grid\FilterAndFind\Program.cs`, trimmed to the parts that touch
`TsgcWinFormsGridFilterPopup`. Open the demo for the whole program.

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

            TsgcWinFormsGridFilterPopup oPopup = DoFindPopup<TsgcWinFormsGridFilterPopup>();
        void IFilterAndFindHost.CloseFilterPopup()
        {
            // Escape closes the popup without applying it (its Cancel button)
            TsgcWinFormsGridFilterPopup oPopup = DoFindPopup<TsgcWinFormsGridFilterPopup>();
            if ((oPopup != null) && oPopup.Visible)
                DoPostKey(oPopup, Keys.Escape);
        }
```
