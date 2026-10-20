# TsgcWpfDashboardTile - Example

From the shipped demo `Suite\PrintPreview\Wpf\PPWindow.cs`, trimmed to the parts that touch
`TsgcWpfDashboardTile`. Open the demo for the whole program.

```csharp
using System;
using System.Collections.Generic;
using System.IO;
using System.Runtime.InteropServices;
using System.Windows;
using System.Windows.Controls;
using System.Windows.Interop;
using System.Windows.Threading;
using esegece.sgcCharts;
using esegece.sgcDashboard;
using esegece.sgcDiagram;
using esegece.sgcGauges;
using esegece.sgcGrid;
using esegece.sgcPivotGrid;
using esegece.sgcPlanner;
using esegece.sgcUICore;

        private TPPTab DoBuildDashboard(TabItem aPage)
        {
            TsgcWpfDashboard oBoard = new TsgcWpfDashboard();
            aPage.Content = oBoard;
            oBoard.Columns = 12;
            oBoard.Gap = 12;
            oBoard.Padding = 12;
            oBoard.RowHeight = 60;
            oBoard.AutoFlow = false;

            TsgcWpfDashboardTile DoTile(int aCol, int aRow, int aColSpan, int aRowSpan, string aTitle, bool aHeader)
            {
                TsgcWpfDashboardTile oResult = new TsgcWpfDashboardTile();
                oResult.Title = aTitle;
                oResult.ShowHeader = aHeader;
                oResult.Col = aCol;
                oResult.Row = aRow;
                oResult.ColSpan = aColSpan;
                oResult.RowSpan = aRowSpan;
                oBoard.Tiles.Add(oResult);
                return oResult;
            }

            // 3 KPI tiles and 1 chart tile
            TsgcWpfDashboardTile oTile;
            for (int i = 0; i < 3; i++)
            {
                oTile = DoTile(i * 4, 0, 4, 2, PPSamples.CS_KPI_TITLES[i], false);
                TsgcWpfKPICard oKPI = new TsgcWpfKPICard();
                oTile.Content = oKPI;
                oKPI.Title = PPSamples.CS_KPI_TITLES[i];
                oKPI.Value = PPSamples.CS_KPI_VALUES[i];
                oKPI.Trend = i == 2 ? TsgcDashboardKPITrend.ktDown : TsgcDashboardKPITrend.ktUp;
                oKPI.TrendValue = PPSamples.CS_KPI_TRENDS[i] + " vs last month";
                oKPI.MaxPoints = 12;
                for (int j = 0; j < 12; j++)
                    oKPI.AddValue(PPSamples.KPIPoint(i, j));
            }
            oTile = DoTile(0, 2, 12, 6, "Sales trend", true);
            TsgcWpfChart oView = new TsgcWpfChart();
            oTile.Content = oView;
            oView.Chart = PPSamples.BuildDashboardChart();
            return DoTab(oBoard.CreatePrintSource, () => oBoard.PrintSettings, oBoard.Print, oBoard.ShowPrintPreview,
                oBoard.ExportToPDF);
        }
```
