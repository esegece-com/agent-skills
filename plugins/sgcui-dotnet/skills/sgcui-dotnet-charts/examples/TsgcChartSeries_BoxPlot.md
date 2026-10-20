# TsgcChartSeries_BoxPlot - Example

From the shipped demo `Charts\BusinessCharts\TBusinessCharts.cs`, trimmed to the parts that touch
`TsgcChartSeries_BoxPlot`. Open the demo for the whole program.

```csharp
using System;
using System.Collections.Generic;
using System.Data;
using System.Globalization;
using esegece.sgcCharts;
using esegece.sgcUICore;

        private static TsgcChart CreateBoxPlot()
        {
            TsgcChart vResult = NewChart("Delivery time", "Days per quarter from raw samples, Tukey whiskers and outliers");
            DoCategories(vResult, CS_QUARTERS);
            vResult.Axes[1].Title = "Days";
            TsgcChartSeries_BoxPlot oBox = new TsgcChartSeries_BoxPlot();
            oBox.Title = "Delivery";
            oBox.ShowMean = true;
            oBox.Chart = vResult;
            oBox.AddValues(0, 3, 4, 4, 5, 5, 6, 6, 7, 8, 18);
            oBox.AddValues(1, 2, 3, 4, 4, 5, 5, 5, 6, 7, 8);
            oBox.AddValues(2, 4, 5, 6, 6, 7, 7, 8, 9, 10, 1, 22);
            oBox.AddValues(3, 3, 3, 4, 5, 5, 6, 6, 6, 7, 15);
            return vResult;
        }
```
