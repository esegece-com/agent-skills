# TsgcChartSeries_Radar - Example

From the shipped demo `Charts\SeriesGallery\TGalleryCharts.cs`, trimmed to the parts that touch
`TsgcChartSeries_Radar`. Open the demo for the whole program.

```csharp
using System;
using System.Globalization;
using esegece.sgcCharts;
using esegece.sgcUICore;

        public static TsgcChart CreateRadar(bool aDark, out TsgcChartSeries_Radar[] aProducts)
        {
            TsgcChart vResult = NewChart(aDark, "Product comparison", "Three products scored on eight criteria");
            vResult.Legend.Position = TsgcChartLegendPosition.clpBottom;
            aProducts = new TsgcChartSeries_Radar[CS_PRODUCTS.Length];
            for (int i = 0; i < CS_PRODUCTS.Length; i++)
            {
                TsgcChartSeries_Radar oRadar = new TsgcChartSeries_Radar();
                oRadar.Title = CS_PRODUCTS[i];
                oRadar.Chart = vResult;
                oRadar.Filled = true;
                for (int j = 0; j < CS_CRITERIA.Length; j++)
                    oRadar.AddItem(CS_CRITERIA[j], CS_SCORES[i][j]);
                aProducts[i] = oRadar;
            }
            return vResult;
        }

        public static void MoveScores(TsgcChartSeries_Radar[] aProducts, int aTick)
        {
            for (int i = 0; i < aProducts.Length; i++)
                for (int j = 0; j < CS_CRITERIA.Length; j++)
                    aProducts[i].SetValueAt(j, CS_SCORES[i][j] + Math.Sin(aTick * 0.35 + i * 2.1 + j * 0.9));
        }
```
