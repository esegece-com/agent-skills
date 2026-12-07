# TsgcChartSeries_Heatmap - Example

From the shipped demo `Charts\SeriesGallery\TGalleryCharts.cs`, trimmed to the parts that touch
`TsgcChartSeries_Heatmap`. Open the demo for the whole program.

```csharp
using System;
using System.Globalization;
using esegece.sgcCharts;
using esegece.sgcUICore;

        public static TsgcChart CreateSpectrogram(bool aDark, out TsgcChartSeries_Heatmap aHeat)
        {
            TsgcChart vResult = NewChart(aDark, "Spectrogram", "30 lines per second, the newest on the right");
            vResult.Legend.Position = TsgcChartLegendPosition.clpBottom;
            vResult.Axes[0].Title = "Time (s)";
            vResult.Axes[1].Title = "Frequency (Hz)";
            // the frequency range of the 64 cells
            vResult.Axes[1].Automatic = false;
            vResult.Axes[1].Minimum = 0;
            vResult.Axes[1].Maximum = CS_SPECTRUM_CELLS * 125;
            aHeat = new TsgcChartSeries_Heatmap();
            aHeat.Title = "Power (dB)";
            aHeat.Chart = vResult;
            aHeat.Capacity = CS_SPECTRUM_CAPACITY;
            aHeat.CellOrigin = 0;
            aHeat.CellStep = 125;
            return vResult;
        }

        public static void AppendSpectrum(TsgcChartSeries_Heatmap aHeat, int aLine)
        {
            double[] vValues = new double[CS_SPECTRUM_CELLS];
            double vTime = (double)aLine / CS_SPECTRUM_LINES_PER_SECOND;
            double vTone1 = 16 + 12 * Math.Sin(vTime * 0.8);
            double vTone2 = 44 + 8 * Math.Cos(vTime * 1.3);
            for (int i = 0; i < CS_SPECTRUM_CELLS; i++)
            {
                // a fixed pseudo random noise floor, the same on every run
                double vHash = Math.Sin(aLine * 12.9898 + i * 78.233) * 43758.5453;
                double vNoise = vHash - Math.Floor(vHash);
                vValues[i] = -90 + 10 * vNoise + 60 * Math.Exp(-Sqr(i - vTone1) / 6) +
                    45 * Math.Exp(-Sqr(i - vTone2) / 3);
            }
            aHeat.AppendLine(vTime, vValues);
        }

        public static TsgcChart CreateMatrix(bool aDark)
        {
            TsgcChart vResult = NewChart(aDark, "Units by region and month", "Darker cells sold more");
            vResult.Legend.Position = TsgcChartLegendPosition.clpRight;
            vResult.Axes[0].AxisType = TsgcChartAxisType.catCategory;
            vResult.Axes[1].AxisType = TsgcChartAxisType.catCategory;
            vResult.Axes[1].MinTickSpacing = 24;
            TsgcChartSeries_Heatmap oHeat = new TsgcChartSeries_Heatmap();
            oHeat.Title = "Units";
            oHeat.Chart = vResult;
            oHeat.Orientation = TsgcChartHeatmapOrientation.chmRows;
            oHeat.ShowValues = true;
            oHeat.CellBorderColor = 0xFFFFFFFF;
            oHeat.BeginUpdate();
            try
            {
                double[] vValues = new double[CS_MONTHS.Length];
                for (int i = 0; i < CS_REGIONS.Length; i++)
                {
                    for (int j = 0; j < CS_MONTHS.Length; j++)
                        vValues[j] = 40 + (i * 37 + j * 23 + i * j * 5) % 60;
                    oHeat.AppendLine(vValues);
                }
                oHeat.SetLineLabels(CS_REGIONS);
                oHeat.SetCellLabels(CS_MONTHS);
            }
            finally
            {
                oHeat.EndUpdate();
            }
            return vResult;
        }

        public static bool SelfTest(string aDemo, double aSeconds, int aPainted, int aCharts,
            TsgcChartSeries_Pie aPie, TsgcChartSeries_Treemap aTree, TsgcChartSeries_Sunburst aSunburst,
            TsgcChartSeries_Heatmap aSpectrum, out string aReport)
        {
            string vSlice = ExplodedSlice(aPie);
            int vLines = aSpectrum.Data.LineCount;
            bool vResult = (aPainted == aCharts) && (vSlice != "") && (aTree.DrillPath != "") &&
                (aSunburst.DrillPath != "") && (vLines > 0);
            aReport = string.Format(CultureInfo.InvariantCulture,
                "{0}: {1:0.0} s, {2} of {3} charts painted, pie slice \"{4}\" exploded, treemap drilled to \"{5}\", " +
                "sunburst drilled to \"{6}\", {7} spectrum lines: {8}", aDemo, aSeconds, aPainted, aCharts, vSlice,
                aTree.DrillPath, aSunburst.DrillPath, vLines, vResult ? "PASS" : "FAIL");
            return vResult;
        }
```
