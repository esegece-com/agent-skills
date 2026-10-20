# TsgcChartSeries_Scatter - Example

From the shipped demo `Charts\ConsoleRender\Program.cs`, trimmed to the parts that touch
`TsgcChartSeries_Scatter`. Open the demo for the whole program.

```csharp
using System;
using System.Globalization;
using System.IO;
using esegece.sgcCharts;
using esegece.sgcUICore;

        private static TsgcChart DoCreateLines(bool aDark)
        {
            TsgcChart oChart = new TsgcChart();
            oChart.Theme = aDark ? TsgcUITheme.utDark : TsgcUITheme.utLight;
            oChart.Title.Text = "Signals";
            oChart.Subtitle.Text = "Line, area and scatter series rendered headless";
            oChart.Axes.Find("X").Title = "Time (s)";
            oChart.Axes.Find("Y").Title = "Amplitude";

            TsgcChartSeries_Area oArea = new TsgcChartSeries_Area();
            oArea.Chart = oChart;
            oArea.Title = "Envelope";
            TsgcChartSeries_Line oLine = new TsgcChartSeries_Line();
            oLine.Chart = oChart;
            oLine.Title = "Sine";
            TsgcChartSeries_Scatter oScatter = new TsgcChartSeries_Scatter();
            oScatter.Chart = oChart;
            oScatter.Title = "Samples";

            // a fixed seed, so every run writes the same image
            Random oRandom = new Random(2026);
            for (int i = 0; i <= 400; i++)
            {
                double vX = i / 20.0;
                oArea.AddXY(vX, 0.6 + 0.4 * Math.Cos(vX / 3));
                oLine.AddXY(vX, Math.Sin(vX) * (0.6 + 0.4 * Math.Cos(vX / 3)));
                if (i % 8 == 0)
                    oScatter.AddXY(vX, Math.Sin(vX) + (oRandom.NextDouble() - 0.5) * 0.4);
            }
            return oChart;
        }
```
