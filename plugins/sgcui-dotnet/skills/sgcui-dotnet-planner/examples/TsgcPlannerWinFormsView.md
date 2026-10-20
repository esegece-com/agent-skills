# TsgcPlannerWinFormsView - Example

From the shipped demo `Suite\BindingWinForms\BindingForm.Test.cs`, trimmed to the parts that touch
`TsgcPlannerWinFormsView`. Open the demo for the whole program.

```csharp
using System;
using System.Collections.Generic;
using System.Data;
using System.Diagnostics;
using System.Globalization;
using System.IO;
using System.Runtime.InteropServices;
using System.Threading;
using System.Windows.Forms;
using esegece.sgcCharts;
using esegece.sgcDiagram;
using esegece.sgcGrid;
using esegece.sgcPivotGrid;
using esegece.sgcPlanner;
using esegece.sgcUICore;

        private static TsgcPlannerData DataOf(TsgcPlannerWinFormsView aView)
        {
            return aView.View.ActiveData;
        }
```
