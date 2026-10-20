# TsgcPivotSource_DataSet - Example

From the shipped demo `Suite\ERP\Modules\ErpModAnalytics.cs`, trimmed to the parts that touch
`TsgcPivotSource_DataSet`. Open the demo for the whole program.

```csharp
using System;
using System.Collections.Generic;
using System.Data;
using System.Drawing;
using System.Globalization;
using System.Runtime.InteropServices;
using System.Threading;
using System.Windows.Forms;
using esegece.sgcCharts;
using esegece.sgcGrid;
using esegece.sgcPivotGrid;
using esegece.sgcToolbar;
using esegece.sgcUICore;

        private TsgcPivotSource_DataSet FSource;
        private void DoEnsureLoaded()
        {
            if (FLoaded)
                return;
            FLoaded = true;
            ErpData vData = ErpData.Instance;
            FFacts = vData.NewSalesFactsTable();
            // closed quarters only: Oct 2024 to Sep 2026, the 24 months of ErpData
            DateTime vEndDate = vData.MonthStart(ErpData.Months - 1).AddMonths(1);
            for (int i = FFacts.Rows.Count - 1; i >= 0; i--)
                if ((DateTime)FFacts.Rows[i]["Date"] >= vEndDate)
                    FFacts.Rows.RemoveAt(i);
            FFacts.AcceptChanges();
            FLineCount = 0;
            FTotalRevenue = 0;
            FTotalMargin = 0;
            foreach (DataRow vRow in FFacts.Rows)
            {
                FLineCount++;
                FTotalRevenue += Convert.ToDouble(vRow["Revenue"], FEn);
                FTotalMargin += Convert.ToDouble(vRow["Margin"], FEn);
            }
            DoCreateLayout();
            FSource = new TsgcPivotSource_DataSet();
            FSource.Columns.Assign(CS_SOURCE_COLUMNS);
            FSource.LiveUpdates = false;
            FSource.DataSet = FFacts;
            FSource.PivotGrid = FGrid;
            FSource.Active = true;
            DoFindColumns();
            DoExpandBest();
            FLblSummary.Caption = string.Format(FEn, "{0} invoice lines, 24 months, {1} EUR revenue, {2:0.0}% margin",
                FLineCount.ToString("#,##0", FEn), FTotalRevenue.ToString("#,##0", FEn),
                FTotalMargin / Math.Max(1, FTotalRevenue) * 100);
            DoUpdateTitles();
            DoLoadChart();
        }
```
