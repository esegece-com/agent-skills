# TsgcChart - Example

From the shipped demo `Charts\BusinessCharts\TBusinessCharts.cs`, trimmed to the parts that touch
`TsgcChart`. Open the demo for the whole program.

```csharp
using System;
using System.Collections.Generic;
using System.Data;
using System.Globalization;
using esegece.sgcCharts;
using esegece.sgcUICore;

        private readonly List<TsgcChartDataSource_DataSet> FSources = new List<TsgcChartDataSource_DataSet>();
        public readonly TsgcChart[] Charts;
        public TsgcChartSeries_RangeArea Range;
        public TsgcChartSeries_Line Forecast;
        public TBusinessCharts()
        {
            Table = new DataTable("Forecast");
            Table.Columns.Add("Day", typeof(double));
            Table.Columns.Add("Low", typeof(double));
            Table.Columns.Add("High", typeof(double));
            Table.Columns.Add("Value", typeof(double));
            for (int i = 0; i < 20; i++)
                AddRow();
            Charts = new TsgcChart[] { CreateBubble(), CreateBoxPlot(), CreateWaterfall(), CreateLive(), CreateBars() };
        }

        private static TsgcChart NewChart(string aTitle, string aSubtitle)
        {
            TsgcChart vResult = new TsgcChart();
            vResult.Theme = TsgcUITheme.utLight;
            vResult.Title.Text = aTitle;
            vResult.Subtitle.Text = aSubtitle;
            vResult.Legend.Position = TsgcChartLegendPosition.clpBottom;
            return vResult;
        }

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

        private static TsgcChart CreateWaterfall()
        {
            TsgcChart vResult = NewChart("Profit bridge", "Steps, a subtotal (Gross) and a total (Net)");
            DoCategories(vResult, CS_STEPS);
            TsgcChartSeries_Waterfall oFall = new TsgcChartSeries_Waterfall();
            oFall.Title = "EUR k";
            oFall.Chart = vResult;
            oFall.AddStep(420);
            oFall.AddStep(130);
            oFall.AddStep(-45);
            oFall.AddSubtotal();
            oFall.AddStep(-210);
            oFall.AddStep(-80);
            oFall.AddStep(-52);
            oFall.AddTotal();
            return vResult;
        }

        private TsgcChart CreateLive()
        {
            TsgcChart vResult = NewChart("Load forecast", "A DataTable bound live, Add row appends a day");
            vResult.Axes[0].Title = "Day";
            vResult.Axes[1].Title = "Load (%)";
            Range = new TsgcChartSeries_RangeArea();
            Range.Title = "Confidence";
            Range.Smooth = true;
            Range.Chart = vResult;
            Forecast = new TsgcChartSeries_Line();
            Forecast.Title = "Forecast";
            Forecast.Smooth = true;
            Forecast.Chart = vResult;
            // the range reads Low from ExtraFields, the line reads Value
            DoBind(Range, "High", "Low");
            DoBind(Forecast, "Value", "");

            TsgcChartAnnotations oNotes = vResult.Annotations;
            TsgcChartAnnotation oBand = oNotes.Add();
            oBand.Kind = TsgcChartAnnotationKind.cakHorizontalBand;
            oBand.Text = "Target";
            oBand.Y1 = 45;
            oBand.Y2 = 65;
            TsgcChartAnnotation oLimit = oNotes.Add();
            oLimit.Kind = TsgcChartAnnotationKind.cakHorizontalLine;
            oLimit.Text = "High limit";
            oLimit.Y1 = CS_ALARM_LIMIT;
            oLimit.Color = sgcCharts_Chart.sgcChartISA101AlarmColor(1);
            oLimit.LineWidth = 2;
            oLimit.Dash = TsgcChartAnnotationDash.cadDash;
            TsgcChartAnnotation oText = oNotes.Add();
            oText.Kind = TsgcChartAnnotationKind.cakText;
            oText.Text = "Maintenance window";
            oText.X1 = 7;
            oText.Y1 = 30;
            TsgcChartAnnotation oCallout = oNotes.Add();
            oCallout.Kind = TsgcChartAnnotationKind.cakCallout;
            oCallout.Text = "Latest";
            oCallout.AnchorSeries = "Forecast";
            oCallout.AnchorPoint = -1;
            oCallout.OffsetX = -70;
            oCallout.OffsetY = -40;
            return vResult;
        }

        private void DoBind(TsgcChartSeries aSeries, string aYField, string aExtraFields)
        {
            TsgcChartDataSource_DataSet oSource = new TsgcChartDataSource_DataSet();
            oSource.Series = aSeries;
            oSource.XField = "Day";
            oSource.YField = aYField;
            oSource.ExtraFields = aExtraFields;
            oSource.DataSet = Table;
            oSource.Live = true;
            FSources.Add(oSource);
        }

        private static TsgcChart CreateBars()
        {
            TsgcChart vResult = NewChart("Survey score", "Bars with a 10% error and a smooth trend line");
            DoCategories(vResult, CS_QUARTERS);
            TsgcChartSeries_Bar oBar = new TsgcChartSeries_Bar();
            oBar.Title = "Score";
            oBar.ErrorBars.Visible = true;
            oBar.ErrorBars.Kind = TsgcChartErrorBarKind.cebPercent;
            oBar.ErrorBars.Value = 10;
            oBar.Chart = vResult;
            TsgcChartSeries_Line oTrend = new TsgcChartSeries_Line();
            oTrend.Title = "Trend";
            oTrend.Smooth = true;
            oTrend.Chart = vResult;
            double[] vScores = { 62, 71, 66, 78 };
            for (int i = 0; i < vScores.Length; i++)
            {
                oBar.AddXY(i, vScores[i]);
                oTrend.AddXY(i, vScores[i] - 4);
            }
            return vResult;
        }

        private static void DoCategories(TsgcChart aChart, string[] aNames)
        {
            aChart.Axes[0].AxisType = TsgcChartAxisType.catCategory;
            foreach (string vName in aNames)
                aChart.Axes[0].Categories.Add(vName);
        }

        public void ApplyTheme(int aTheme)
        {
            foreach (TsgcChart oChart in Charts)
                if (aTheme == 2)
                    oChart.ApplyISA101Theme();
                else
                    oChart.Theme = aTheme == 1 ? TsgcUITheme.utDark : TsgcUITheme.utLight;
        }

        public void Dispose()
        {
            foreach (TsgcChartDataSource_DataSet oSource in FSources)
                oSource.Dispose();
            foreach (TsgcChart oChart in Charts)
                oChart.Dispose();
            Table.Dispose();
        }
```
