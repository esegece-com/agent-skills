# TsgcChartSeries_RangeArea - Example

From the shipped demo `Charts\BusinessCharts\TBusinessCharts.cs`, trimmed to the parts that touch
`TsgcChartSeries_RangeArea`. Open the demo for the whole program.

```csharp
using System;
using System.Collections.Generic;
using System.Data;
using System.Globalization;
using esegece.sgcCharts;
using esegece.sgcUICore;

        public TsgcChartSeries_RangeArea Range;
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
```
