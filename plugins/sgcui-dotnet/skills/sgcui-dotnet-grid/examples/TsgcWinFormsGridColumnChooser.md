# TsgcWinFormsGridColumnChooser - Example

From the shipped demo `Grid\FilterAndFind\Program.cs`, trimmed to the parts that touch
`TsgcWinFormsGridColumnChooser`. Open the demo for the whole program.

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

            TsgcWinFormsGridColumnChooser oChooser = DoFindPopup<TsgcWinFormsGridColumnChooser>();
            TsgcWinFormsGridColumnChooser oChooser = DoFindPopup<TsgcWinFormsGridColumnChooser>();
        void IFilterAndFindHost.CloseChooser()
        {
            TsgcWinFormsGridColumnChooser oChooser = DoFindPopup<TsgcWinFormsGridColumnChooser>();
            if ((oChooser != null) && oChooser.Visible)
                DoPostKey(oChooser, Keys.Escape);
        }
```
