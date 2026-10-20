# TsgcChartDataSource_DataSet - Example

From the shipped demo `Charts\BusinessCharts\TBusinessCharts.cs`, trimmed to the parts that touch
`TsgcChartDataSource_DataSet`. Open the demo for the whole program.

```csharp
using System;
using System.Collections.Generic;
using System.Data;
using System.Globalization;
using esegece.sgcCharts;
using esegece.sgcUICore;

        private readonly List<TsgcChartDataSource_DataSet> FSources = new List<TsgcChartDataSource_DataSet>();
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

        public void Dispose()
        {
            foreach (TsgcChartDataSource_DataSet oSource in FSources)
                oSource.Dispose();
            foreach (TsgcChart oChart in Charts)
                oChart.Dispose();
            Table.Dispose();
        }
```
