# TsgcChartSeries_Funnel - Example

From the shipped demo `Charts\SeriesGallery\TGalleryCharts.cs`, trimmed to the parts that touch
`TsgcChartSeries_Funnel`. Open the demo for the whole program.

```csharp
using System;
using System.Globalization;
using esegece.sgcCharts;
using esegece.sgcUICore;

        public static TsgcChart CreateFunnel(bool aDark, out TsgcChartSeries_Funnel aFunnel)
        {
            TsgcChart vResult = NewChart(aDark, "Sales funnel", "Six stages from the first visit to the won deal");
            vResult.Legend.Position = TsgcChartLegendPosition.clpRight;
            aFunnel = new TsgcChartSeries_Funnel();
            aFunnel.Title = "Deals";
            aFunnel.Chart = vResult;
            for (int i = 0; i < CS_STAGES.Length; i++)
                aFunnel.AddItem(CS_STAGES[i], CS_STAGE_VALUES[i]);
            return vResult;
        }

        public static void MoveFunnel(TsgcChartSeries_Funnel aFunnel, int aTick)
        {
            for (int i = 0; i < CS_STAGES.Length; i++)
                aFunnel.SetValueAt(i, Math.Round(CS_STAGE_VALUES[i] * (1 + 0.06 * Math.Sin(aTick * 0.4 + i * 1.7))));
        }
```
