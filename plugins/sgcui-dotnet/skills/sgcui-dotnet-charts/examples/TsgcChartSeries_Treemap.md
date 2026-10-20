# TsgcChartSeries_Treemap - Example

From the shipped demo `Charts\SeriesGallery\TGalleryCharts.cs`, trimmed to the parts that touch
`TsgcChartSeries_Treemap`. Open the demo for the whole program.

```csharp
using System;
using System.Globalization;
using esegece.sgcCharts;
using esegece.sgcUICore;

        public static TsgcChart CreateTreemap(bool aDark, out TsgcChartSeries_Treemap aTree)
        {
            TsgcChart vResult = NewChart(aDark, "Sales by continent, country and city",
                "Click a tile to drill down, click the breadcrumb to go back up");
            vResult.Legend.Visible = false;
            aTree = new TsgcChartSeries_Treemap();
            aTree.Title = "Sales";
            aTree.Chart = vResult;
            aTree.DrillOnClick = true;
            aTree.BeginUpdate();
            try
            {
                aTree.AddItem("Europe/Spain/Madrid", 120);
                aTree.AddItem("Europe/Spain/Barcelona", 95);
                aTree.AddItem("Europe/Spain/Valencia", 40);
                aTree.AddItem("Europe/France/Paris", 140);
                aTree.AddItem("Europe/France/Lyon", 55);
                aTree.AddItem("Europe/France/Marseille", 35);
                aTree.AddItem("Europe/Germany/Berlin", 110);
                aTree.AddItem("Europe/Germany/Munich", 80);
                aTree.AddItem("Europe/Germany/Hamburg", 60);
                aTree.AddItem("Europe/Italy/Rome", 70);
                aTree.AddItem("Europe/Italy/Milan", 85);
                aTree.AddItem("America/USA/New York", 210);
                aTree.AddItem("America/USA/Chicago", 90);
                aTree.AddItem("America/USA/Austin", 45);
                aTree.AddItem("America/Canada/Toronto", 75);
                aTree.AddItem("America/Canada/Vancouver", 50);
                aTree.AddItem("America/Brazil/Sao Paulo", 65);
                aTree.AddItem("America/Brazil/Rio", 40);
                aTree.AddItem("Asia/Japan/Tokyo", 160);
                aTree.AddItem("Asia/Japan/Osaka", 70);
                aTree.AddItem("Asia/China/Shanghai", 130);
                aTree.AddItem("Asia/China/Beijing", 115);
                aTree.AddItem("Asia/India/Mumbai", 60);
                aTree.AddItem("Asia/India/Delhi", 55);
            }
            finally
            {
                aTree.EndUpdate();
            }
            return vResult;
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
