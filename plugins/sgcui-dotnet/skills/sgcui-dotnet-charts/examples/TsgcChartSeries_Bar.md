# TsgcChartSeries_Bar - Example

From the shipped demo `Charts\ConsoleRender\Program.cs`, trimmed to the parts that touch
`TsgcChartSeries_Bar`. Open the demo for the whole program.

```csharp
using System;
using System.Globalization;
using System.IO;
using esegece.sgcCharts;
using esegece.sgcUICore;

        private static TsgcChart DoCreateBars(bool aDark)
        {
            TsgcChart oChart = new TsgcChart();
            oChart.Theme = aDark ? TsgcUITheme.utDark : TsgcUITheme.utLight;
            oChart.Title.Text = "Monthly volume";
            oChart.Subtitle.Text = "Bar series rendered headless";
            oChart.Axes.Find("X").Title = "Month";
            oChart.Axes.Find("Y").Title = "Units";

            TsgcChartSeries_Bar oBar = new TsgcChartSeries_Bar();
            oBar.Chart = oChart;
            oBar.Title = "2026";
            double[] vValues = { 120, 135, 128, 150, 172, 168, 190, 205, 198, 220, 240, 262 };
            for (int i = 0; i < vValues.Length; i++)
                oBar.AddXY(i + 1, vValues[i]);
            return oChart;
        }
```
