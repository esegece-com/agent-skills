# TsgcChartSeries_Pie - Example

From the shipped demo `Charts\SeriesGallery\TGalleryCharts.cs`, trimmed to the parts that touch
`TsgcChartSeries_Pie`. Open the demo for the whole program.

```csharp
using System;
using System.Globalization;
using esegece.sgcCharts;
using esegece.sgcUICore;

        public static TsgcChart CreatePie(bool aDark, bool aDonut, out TsgcChartSeries_Pie aPie)
        {
            TsgcChart vResult = NewChart(aDark, "Sales by region",
                "Click a slice to explode it, the regions under 4% are merged into Others");
            vResult.Legend.Position = TsgcChartLegendPosition.clpRight;
            aPie = new TsgcChartSeries_Pie();
            aPie.Title = "Sales";
            aPie.Chart = vResult;
            aPie.AddItem("Europe", 342);
            aPie.AddItem("North America", 296);
            aPie.AddItem("Asia", 254);
            aPie.AddItem("South America", 61);
            aPie.AddItem("Africa", 18);
            aPie.AddItem("Oceania", 14);
            aPie.AddItem("Middle East", 12);
            aPie.OthersThreshold = 4;
            aPie.ExplodeOnClick = true;
            aPie.Labels = TsgcChartSliceLabels.cslOutside;
            if (aDonut)
                aPie.InnerRadiusPercent = 55;
            return vResult;
        }

        public static string ExplodedSlice(TsgcChartSeries_Pie aPie)
        {
            for (int i = 0; i < aPie.Slices.Count; i++)
                if (((TsgcChartPieSlice)aPie.Slices[i]).Exploded)
                    return aPie.Slices[i].Text;
            if (aPie.OthersExploded)
                return aPie.OthersText;
            return "";
        }

        public static bool SelfTest(string aDemo, double aSeconds, int aPainted, int aCharts,
            TsgcChartSeries_Pie aPie, TsgcChartSeries_Treemap aTree, TsgcChartSeries_Heatmap aSpectrum,
            out string aReport)
        {
            string vSlice = ExplodedSlice(aPie);
            int vLines = aSpectrum.Data.LineCount;
            bool vResult = (aPainted == aCharts) && (vSlice != "") && (aTree.DrillPath != "") && (vLines > 0);
            aReport = string.Format(CultureInfo.InvariantCulture,
                "{0}: {1:0.0} s, {2} of {3} charts painted, pie slice \"{4}\" exploded, treemap drilled to \"{5}\", " +
                "{6} spectrum lines: {7}", aDemo, aSeconds, aPainted, aCharts, vSlice, aTree.DrillPath, vLines,
                vResult ? "PASS" : "FAIL");
            return vResult;
        }
```
