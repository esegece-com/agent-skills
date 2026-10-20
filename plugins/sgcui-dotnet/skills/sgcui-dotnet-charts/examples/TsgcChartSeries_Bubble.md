# TsgcChartSeries_Bubble - Example

From the shipped demo `Charts\BusinessCharts\TBusinessCharts.cs`, trimmed to the parts that touch
`TsgcChartSeries_Bubble`. Open the demo for the whole program.

```csharp
using System;
using System.Collections.Generic;
using System.Data;
using System.Globalization;
using esegece.sgcCharts;
using esegece.sgcUICore;

        private static TsgcChart CreateBubble()
        {
            TsgcChart vResult = NewChart("Markets", "Growth against margin, the bubble area is the revenue");
            vResult.Axes[0].Title = "Growth (%)";
            vResult.Axes[1].Title = "Margin (%)";
            TsgcChartSeries_Bubble oBubble = new TsgcChartSeries_Bubble();
            oBubble.Title = "Markets";
            oBubble.Chart = vResult;
            double[,] vData = { { 2, 18, 120 }, { 5, 24, 60 }, { 8, 12, 250 }, { 11, 30, 35 }, { 4, 9, 180 },
                { 14, 21, 90 }, { 7, 27, 150 } };
            for (int i = 0; i < vData.GetLength(0); i++)
                oBubble.AddBubble(vData[i, 0], vData[i, 1], vData[i, 2]);
            return vResult;
        }
```
