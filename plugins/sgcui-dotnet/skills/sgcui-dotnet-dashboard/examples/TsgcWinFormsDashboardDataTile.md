# TsgcWinFormsDashboardDataTile - Example

From the shipped demo `Dashboard\DashboardDesigner\Program.cs`, trimmed to the parts that touch
`TsgcWinFormsDashboardDataTile`. Open the demo for the whole program.

```csharp
using System;
using System.Collections.Generic;
using System.Drawing;
using System.Drawing.Imaging;
using System.IO;
using System.Windows.Forms;
using esegece.sgcDashboard;
using esegece.sgcUICore;

        private void DoTileAdded(object Sender, TsgcWinFormsDashboardTile aTile)
        {
            // the range of a gauge first: a value bound before it would be clamped
            if (aTile is TsgcWinFormsDashboardGaugeTile)
                ((TsgcWinFormsDashboardGaugeTile)aTile).Maximum = 5000;
            if (aTile is TsgcWinFormsDashboardDataTile)
                ((TsgcWinFormsDashboardDataTile)aTile).DataSource = dsSales;
            if (aTile is TsgcWinFormsDashboardChartTile)
            {
                TsgcWinFormsDashboardChartTile oChart = (TsgcWinFormsDashboardChartTile)aTile;
                aTile.Title = "Revenue by month";
                oChart.ArgumentColumn = "Month";
                oChart.ValueColumns.Clear();
                oChart.ValueColumns.Add("Revenue");
            }
            else if (aTile is TsgcWinFormsDashboardGaugeTile)
            {
                aTile.Title = "Units";
                ((TsgcWinFormsDashboardGaugeTile)aTile).ValueColumn = "Units";
            }
            else if (aTile is TsgcWinFormsDashboardGridTile)
                aTile.Title = "Sales";
            else if (aTile is TsgcWinFormsDashboardPivotTile)
            {
                TsgcWinFormsDashboardPivotTile oPivot = (TsgcWinFormsDashboardPivotTile)aTile;
                aTile.Title = "Revenue by region and product";
                oPivot.RowField = "Region";
                oPivot.ColumnField = "Product";
                oPivot.ValueField = "Revenue";
            }
            else if (aTile is TsgcWinFormsDashboardMapTile)
            {
                TsgcWinFormsDashboardMapTile oMap = (TsgcWinFormsDashboardMapTile)aTile;
                aTile.Title = "Sales by country";
                oMap.LatitudeColumn = "Lat";
                oMap.LongitudeColumn = "Lon";
                oMap.LabelColumn = "Country";
            }
            DoUpdateStatus();
        }
```
