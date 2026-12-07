# TsgcWpfDashboardDataTile - Example

From the shipped demo `Dashboard\DashboardDesignerWpf\MainWindow.xaml.cs`, trimmed to the parts that touch
`TsgcWpfDashboardDataTile`. Open the demo for the whole program.

```csharp
using System;
using System.Collections.Generic;
using System.IO;
using System.Windows;
using System.Windows.Controls;
using System.Windows.Controls.Primitives;
using System.Windows.Media;
using System.Windows.Media.Imaging;
using System.Windows.Threading;
using esegece.sgcDashboard;
using esegece.sgcUICore;

        private void DoTileAdded(object Sender, TsgcWpfDashboardTileEventArgs e)
        {
            TsgcWpfDashboardTile oTile = e.Tile;
            // the range of a gauge first: a value bound before it would be clamped
            if (oTile is TsgcWpfDashboardGaugeTile)
                ((TsgcWpfDashboardGaugeTile)oTile).Maximum = 5000;
            if (oTile is TsgcWpfDashboardDataTile)
                ((TsgcWpfDashboardDataTile)oTile).DataSource = dsSales;
            if (oTile is TsgcWpfDashboardChartTile)
            {
                TsgcWpfDashboardChartTile oChart = (TsgcWpfDashboardChartTile)oTile;
                oTile.Title = "Revenue by month";
                oChart.ArgumentColumn = "Month";
                oChart.ValueColumns.Clear();
                oChart.ValueColumns.Add("Revenue");
            }
            else if (oTile is TsgcWpfDashboardGaugeTile)
            {
                oTile.Title = "Units";
                ((TsgcWpfDashboardGaugeTile)oTile).ValueColumn = "Units";
            }
            else if (oTile is TsgcWpfDashboardGridTile)
                oTile.Title = "Sales";
            else if (oTile is TsgcWpfDashboardPivotTile)
            {
                TsgcWpfDashboardPivotTile oPivot = (TsgcWpfDashboardPivotTile)oTile;
                oTile.Title = "Revenue by region and product";
                oPivot.RowField = "Region";
                oPivot.ColumnField = "Product";
                oPivot.ValueField = "Revenue";
            }
            else if (oTile is TsgcWpfDashboardMapTile)
            {
                TsgcWpfDashboardMapTile oMap = (TsgcWpfDashboardMapTile)oTile;
                oTile.Title = "Sales by country";
                oMap.LatitudeColumn = "Lat";
                oMap.LongitudeColumn = "Lon";
                oMap.LabelColumn = "Country";
            }
            DoUpdateStatus();
        }
```
