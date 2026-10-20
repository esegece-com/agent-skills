# TsgcChartSeries_Waterfall - Example

From the shipped demo `Charts\BusinessCharts\TBusinessCharts.cs`, trimmed to the parts that touch
`TsgcChartSeries_Waterfall`. Open the demo for the whole program.

```csharp
using System;
using System.Collections.Generic;
using System.Data;
using System.Globalization;
using esegece.sgcCharts;
using esegece.sgcUICore;

        private static TsgcChart CreateWaterfall()
        {
            TsgcChart vResult = NewChart("Profit bridge", "Steps, a subtotal (Gross) and a total (Net)");
            DoCategories(vResult, CS_STEPS);
            TsgcChartSeries_Waterfall oFall = new TsgcChartSeries_Waterfall();
            oFall.Title = "EUR k";
            oFall.Chart = vResult;
            oFall.AddStep(420);
            oFall.AddStep(130);
            oFall.AddStep(-45);
            oFall.AddSubtotal();
            oFall.AddStep(-210);
            oFall.AddStep(-80);
            oFall.AddStep(-52);
            oFall.AddTotal();
            return vResult;
        }
```
