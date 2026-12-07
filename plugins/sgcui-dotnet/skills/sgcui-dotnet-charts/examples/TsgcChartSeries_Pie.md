# TsgcChartSeries_Pie - Example

From the shipped demo `Spreadsheet\SpreadsheetCharts\Program.cs`, trimmed to the parts that touch
`TsgcChartSeries_Pie`. Open the demo for the whole program.

```csharp
using System;
using System.Collections.Generic;
using System.Drawing;
using System.Globalization;
using System.IO;
using System.Runtime.InteropServices;
using System.Threading.Tasks;
using System.Windows.Forms;
using esegece.sgcCharts;
using esegece.sgcGrid;
using esegece.sgcSpreadsheet;
using esegece.sgcUICore;

        private void DoTestCharts()
        {
            TsgcSpreadsheetCharts oCharts = Sheet.Charts;
            DoCheck("three charts on the sheet", oCharts.Count == 3);
            TsgcSpreadsheetChart oColumn = oCharts[0];
            TsgcSpreadsheetChart oLine = oCharts[1];
            TsgcSpreadsheetChart oPie = oCharts[2];
            DoCheck("column, line and pie", (oColumn.ChartType == TsgcSpreadsheetChartType.sctColumn) &&
                (oLine.ChartType == TsgcSpreadsheetChartType.sctLine) && (oPie.ChartType == TsgcSpreadsheetChartType.sctPie));
            DoCheck("the header row names the series (Revenue, Costs)", (oColumn.Chart.SeriesCount == 2) &&
                (oColumn.Chart.Series(0).Title == "Revenue") && (oColumn.Chart.Series(1).Title == "Costs"));
            DoCheck("the first column gives the categories", oColumn.Chart.FindAxis("X").Categories.CommaText ==
                "Jan,Feb,Mar,Apr,May,Jun");
            DoCheck("the line chart reads the formula column (Profit of Jan)", (oLine.Chart.SeriesCount == 3) &&
                (YOf(oLine, 2, 0) == 11000));
            TsgcChartSeries_Pie oSlices = (TsgcChartSeries_Pie)oPie.Chart.Series(0);
            DoCheck("the pie chart has the four regions", (oSlices.ItemCount() == 4) && (oSlices.Items[2].Text == "East"));
            DoCheck("the charts are anchored as set", (oColumn.AnchorRow == 7) && (oColumn.AnchorCol == 0) &&
                (oPie.AnchorRow == 0) && (oPie.AnchorCol == 8));

            // an edit of a source cell: every chart of the range follows
            Sheet.SetCellInput(1, 1, "50000");
            Pump();
            DoCheck("the column chart follows an edit", YOf(oColumn, 0, 0) == 50000);
            DoCheck("the line chart follows through the formula", YOf(oLine, 2, 0) == 19000);
            Sheet.SetCellInput(1, 6, "40");
            Pump();
            oSlices = (TsgcChartSeries_Pie)oPie.Chart.Series(0);
            DoCheck("the pie chart follows an edit", oSlices.Items[0].Value == 40);

            // a chart of the selection, then Delete
            Sheet.SelectRange(0, 0, 6, 1);
            TsgcSpreadsheetChart oAdded = DoAddFromSelection(TsgcSpreadsheetChartType.sctColumn);
            Pump();
            DoCheck("a chart of the selection (A1:B7) is added and selected", (oAdded != null) &&
                (oAdded.Title == "A1:B7") && (Sheet.Charts.Count == 4) && (Sheet.ChartLayer.Selected == oAdded));
            DoDeleteChart();
            Pump();
            DoCheck("Delete removes the selected chart", (Sheet.Charts.Count == 3) && (Sheet.ChartLayer.Selected == null));
            Sheet.SelectRange(1, 1, 1, 1);
            DoCheck("one cell selected: no chart is added", (DoAddFromSelection(TsgcSpreadsheetChartType.sctLine) == null) &&
                (Sheet.Charts.Count == 3));
        }
```
