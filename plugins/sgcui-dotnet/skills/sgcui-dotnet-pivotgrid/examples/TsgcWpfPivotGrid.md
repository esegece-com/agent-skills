# TsgcWpfPivotGrid - Example

From the shipped demo `Suite\PrintPreview\Wpf\PPWindow.cs`, trimmed to the parts that touch
`TsgcWpfPivotGrid`. Open the demo for the whole program.

```csharp
using System;
using System.Collections.Generic;
using System.IO;
using System.Runtime.InteropServices;
using System.Windows;
using System.Windows.Controls;
using System.Windows.Interop;
using System.Windows.Threading;
using esegece.sgcCharts;
using esegece.sgcDashboard;
using esegece.sgcDiagram;
using esegece.sgcGauges;
using esegece.sgcGrid;
using esegece.sgcPivotGrid;
using esegece.sgcPlanner;
using esegece.sgcUICore;

        private TPPTab DoBuildPivot(TabItem aPage)
        {
            TsgcWpfPivotGrid oPivot = new TsgcWpfPivotGrid();
            aPage.Content = oPivot;
            PPSamples.FillPivot(oPivot.Pivot);
            return DoTab(oPivot.CreatePrintSource, () => oPivot.PrintSettings, oPivot.Print, oPivot.ShowPrintPreview,
                oPivot.ExportToPDF);
        }
```
