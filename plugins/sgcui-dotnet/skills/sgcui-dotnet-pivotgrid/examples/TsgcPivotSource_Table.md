# TsgcPivotSource_Table - Example

From the shipped demo `PivotGrid\GridToPivotToChart\Program.cs`, trimmed to the parts that touch
`TsgcPivotSource_Table`. Open the demo for the whole program.

```csharp
using System;
using System.Collections.Generic;
using System.Diagnostics;
using System.Drawing;
using System.Globalization;
using System.IO;
using System.Threading;
using System.Windows.Forms;
using esegece.sgcCharts;
using esegece.sgcGrid;
using esegece.sgcPivotGrid;
using esegece.sgcUICore;

        private readonly TsgcPivotSource_Table PivotSource;
        public TFRMGridToPivotToChart(string aTestFile)
        {
            FTestFile = aTestFile;
            Text = "sgcPivotGrid - GridToPivotToChart: from a Grid through a Pivot into a Chart";
            ClientSize = new Size(1200, 700);
            StartPosition = FormStartPosition.CenterScreen;

            pnlTop = new Panel { Dock = DockStyle.Top, Height = 40 };
            btnRandomize = new Button { Text = "Randomize sales", Left = 12, Top = 8, Width = 110 };
            btnAddOrder = new Button { Text = "Add order", Left = 128, Top = 8, Width = 90 };
            lblInfo = new Label { Left = 230, Top = 12, Width = 960, AutoSize = false };
            pnlTop.Controls.AddRange(new Control[] { btnRandomize, btnAddOrder, lblInfo });

            // the orders, one grid row each; Sales can be edited in place in the
            // Registered edition
            Grid = new TsgcWinFormsGrid { Dock = DockStyle.Fill };
            TsgcGridColumn oColumn = Grid.Columns.Add("Order", "Order", TsgcGridDataType.gdtInteger);
            oColumn.Editable = false;
            oColumn.Width = 60;
            Grid.Columns.Add("Region", "Region");
            Grid.Columns.Add("Channel", "Channel");
            Grid.Columns.Add("Product", "Product");
            Grid.Columns.Add("Quantity", "Qty", TsgcGridDataType.gdtInteger).Width = 50;
            Grid.Columns.Add("Sales", "Sales", TsgcGridDataType.gdtFloat).DisplayFormat = "#,##0.00";
#if !SGC_COMMUNITY
            Grid.ReadOnly = false;
#endif

            PivotGrid = new TsgcWinFormsPivotGrid { Dock = DockStyle.Fill };

            // the chart: the table link adds one bar series per channel, the regions on a category axis
            Chart = new TsgcChart();
            Chart.Title.Text = "Sales by region and channel, read from the pivot result";
            Chart.MaxFPS = 30;
            if (Chart.Axes.Count == 0)
            {
                TsgcChartAxis oAxis = Chart.Axes.Add();
                oAxis.Name = "X";
                oAxis.Position = TsgcChartAxisPosition.capBottom;
                oAxis = Chart.Axes.Add();
                oAxis.Name = "Y";
            }
            Chart.Axes[0].AxisType = TsgcChartAxisType.catCategory;
            Chart.Axes[0].Title = "Region";
            if (Chart.Axes.Count > 1)
                Chart.Axes[1].Title = "Sales";
            WinFormsChart = new TsgcWinFormsChart { Dock = DockStyle.Fill };
            WinFormsChart.Chart = Chart;

            splRight = new SplitContainer { Dock = DockStyle.Fill, Orientation = Orientation.Horizontal };
            splRight.Panel1.Controls.Add(PivotGrid);
            splRight.Panel2.Controls.Add(WinFormsChart);
            splMain = new SplitContainer { Dock = DockStyle.Fill };
            splMain.Panel1.Controls.Add(Grid);
            splMain.Panel2.Controls.Add(splRight);
            Controls.Add(splMain);
            Controls.Add(pnlTop);
            splMain.SplitterDistance = 480;
            splRight.SplitterDistance = 230;

            // the info label follows every new pivot result
            PivotGrid.Pivot.OnCalculated = s => DoUpdateInfo();
            DoCreateLayout();

            // grid -> pivot: the pivot source copies the grid into the engine of
            // the pivot grid and reloads it on every change of the grid data
            PivotSource = new TsgcPivotSource_Table();
            PivotSource.Table = Grid;
            PivotSource.PivotGrid = PivotGrid;
            PivotSource.Active = true;
            // pivot -> chart: the table link turns the Region column into the
            // categories of the X axis and every value column into a bar series
            TableLink = new TsgcChartTableLink();
            TableLink.Chart = Chart;
            TableLink.AxisX = "X";
            TableLink.Table = PivotGrid;

            DoLoadOrders();
            DoUpdateInfo();

            btnRandomize.Click += (s, e) => DoRandomize();
            btnAddOrder.Click += (s, e) => DoAddOrder(CS_REGIONS[FRandom.Next(CS_REGIONS.Length)],
                CS_CHANNELS[FRandom.Next(CS_CHANNELS.Length)], CS_PRODUCTS[0], 1, 1200);
            FormClosed += (s, e) =>
            {
                TableLink.Dispose();
                PivotSource.Dispose();
            };

            if (FTestFile != null)
            {
                StartPosition = FormStartPosition.Manual;
                Location = new Point(-32000, -32000);
                ShowInTaskbar = false;
                Shown += (s, e) => BeginInvoke(new Action(DoRunTest));
            }
        }
```
