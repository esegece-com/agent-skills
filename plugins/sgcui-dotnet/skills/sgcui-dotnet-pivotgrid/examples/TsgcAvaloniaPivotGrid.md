# TsgcAvaloniaPivotGrid - Example

From the shipped demo `Suite\PrintPreview\Avalonia\PPWindow.cs`, trimmed to the parts that touch
`TsgcAvaloniaPivotGrid`. Open the demo for the whole program.

```csharp
using System;
using System.Collections.Generic;
using System.IO;
using System.Runtime.InteropServices;
using Avalonia;
using Avalonia.Controls;
using Avalonia.Interactivity;
using Avalonia.Layout;
using Avalonia.Platform;
using Avalonia.Platform.Storage;
using Avalonia.Threading;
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
            TsgcAvaloniaPivotGrid oPivot = new TsgcAvaloniaPivotGrid();
            aPage.Content = oPivot;
            PPSamples.FillPivot(oPivot.Pivot);
            return DoTab(oPivot.CreatePrintSource, () => oPivot.PrintSettings, oPivot.Print, oPivot.ShowPrintPreview,
                oPivot.ExportToPDF);
        }
```
