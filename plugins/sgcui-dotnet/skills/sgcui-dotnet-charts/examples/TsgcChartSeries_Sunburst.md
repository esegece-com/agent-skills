# TsgcChartSeries_Sunburst - Example

From the shipped demo `Charts\SeriesHeadless\Program.cs`, trimmed to the parts that touch
`TsgcChartSeries_Sunburst`. Open the demo for the whole program.

```csharp
using System;
using System.Globalization;
using System.IO;
using esegece.sgcCharts;

        private static int Main(string[] args)
        {
            string vFolder = Directory.GetCurrentDirectory();
            bool vDark = false;
            int vWidth = 900;
            int vHeight = 600;
            double vScale = 1;
            for (int i = 0; i < args.Length; i++)
            {
                string vArg = args[i].ToLowerInvariant();
                if (vArg == "-dark")
                    vDark = true;
                else if ((vArg == "-width") && (i < args.Length - 1))
                    vWidth = int.Parse(args[++i], CultureInfo.InvariantCulture);
                else if ((vArg == "-height") && (i < args.Length - 1))
                    vHeight = int.Parse(args[++i], CultureInfo.InvariantCulture);
                else if ((vArg == "-scale") && (i < args.Length - 1))
                    vScale = double.Parse(args[++i], CultureInfo.InvariantCulture);
                else
                    vFolder = args[i];
            }
            Directory.CreateDirectory(vFolder);

            Console.WriteLine("sgcCharts " + TsgcChartsConst.CS_SGC_CHARTS_VERSION + " (" +
                TsgcChartsConst.CS_SGC_CHARTS_EDITION + "), series rendered headless");

            TsgcChartSeries_Pie oPie;
            TsgcChart oChart = TGalleryCharts.CreatePie(vDark, false, out oPie);
            ((TsgcChartPieSlice)oPie.Slices[0]).Exploded = true;
            DoRender(oChart, vFolder, "pie", vWidth, vHeight, vScale);

            DoRender(TGalleryCharts.CreatePie(vDark, true, out oPie), vFolder, "donut", vWidth, vHeight, vScale);

            TsgcChartSeries_Radar[] vProducts;
            DoRender(TGalleryCharts.CreateRadar(vDark, out vProducts), vFolder, "radar", vWidth, vHeight, vScale);

            // ten seconds of spectrum, the capacity of the series
            TsgcChartSeries_Heatmap oSpectrum;
            oChart = TGalleryCharts.CreateSpectrogram(vDark, out oSpectrum);
            oSpectrum.BeginUpdate();
            try
            {
                for (int i = 0; i < TGalleryCharts.CS_SPECTRUM_CAPACITY; i++)
                    TGalleryCharts.AppendSpectrum(oSpectrum, i);
            }
            finally
            {
                oSpectrum.EndUpdate();
            }
            oChart.Axes[0].Automatic = false;
            oChart.Axes[0].Minimum = 0;
            oChart.Axes[0].Maximum = (double)TGalleryCharts.CS_SPECTRUM_CAPACITY /
                TGalleryCharts.CS_SPECTRUM_LINES_PER_SECOND;
            DoRender(oChart, vFolder, "spectrogram", vWidth, vHeight, vScale);

            DoRender(TGalleryCharts.CreateMatrix(vDark), vFolder, "matrix", vWidth, vHeight, vScale);

            TsgcChartSeries_Treemap oTree;
            oChart = TGalleryCharts.CreateTreemap(vDark, out oTree);
            oTree.DrillPath = "Europe";
            DoRender(oChart, vFolder, "treemap", vWidth, vHeight, vScale);

            TsgcChartSeries_Funnel oFunnel;
            DoRender(TGalleryCharts.CreateFunnel(vDark, out oFunnel), vFolder, "funnel", vWidth, vHeight, vScale);

            TsgcChartSeries_Bullet oBullet;
            DoRender(TGalleryCharts.CreateBullet(vDark, out oBullet), vFolder, "bullet", vWidth, vHeight, vScale);

            TsgcChartSeries_Sankey oSankey;
            DoRender(TGalleryCharts.CreateSankey(vDark, out oSankey), vFolder, "sankey", vWidth, vHeight, vScale);

            TsgcChartSeries_Sunburst oSunburst;
            oChart = TGalleryCharts.CreateSunburst(vDark, out oSunburst);
            oSunburst.DrillPath = "Europe";
            DoRender(oChart, vFolder, "sunburst", vWidth, vHeight, vScale);

            TsgcChartSeries_Tornado oTornado;
            DoRender(TGalleryCharts.CreateTornado(vDark, out oTornado), vFolder, "tornado", vWidth, vHeight, vScale);

            // ten minutes of trend, the window over the last minute
            TsgcChartSeries_Line oTrend;
            oChart = TGalleryCharts.CreateRangeSelector(vDark, out oTrend);
            TGalleryCharts.ShowLastMinute(oChart, TGalleryCharts.CS_TREND_HISTORY);
            DoRender(oChart, vFolder, "rangeselector", vWidth, vHeight, vScale);
            return 0;
        }
```
