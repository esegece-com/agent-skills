# TsgcWinFormsPivotFieldList - Example

From the shipped demo `PivotGrid\PivotChart\Program.cs`, trimmed to the parts that touch
`TsgcWinFormsPivotFieldList`. Open the demo for the whole program.

```csharp
using System;
using System.Collections.Generic;
using System.Diagnostics;
using System.Drawing;
using System.IO;
using System.Text;
using System.Threading;
using System.Windows.Forms;
using esegece.sgcCharts;
using esegece.sgcPivotGrid;
using esegece.sgcUICore;

        private readonly TsgcWinFormsPivotFieldList FieldList;
        public TFRMPivotChart(string aTestFile)
        {
            FTestFile = aTestFile;
            Text = "sgcPivotGrid - PivotChart: field buttons, chart designer and chart layout";
            ClientSize = new Size(1240, 760);
            StartPosition = FormStartPosition.CenterScreen;

            pnlTop = new Panel { Dock = DockStyle.Top, Height = 41 };
            lblKind = new Label { Text = "Chart type", Left = 12, Top = 12, Width = 62 };
            cboKind = new ComboBox { Left = 76, Top = 9, Width = 152, DropDownStyle = ComboBoxStyle.DropDownList };
            btnDesigner = new Button { Text = "Chart designer...", Left = 236, Top = 8, Width = 120 };
            btnSave = new Button { Text = "Save layout", Left = 362, Top = 8, Width = 90 };
            btnLoad = new Button { Text = "Load layout", Left = 456, Top = 8, Width = 90 };
            btnPNG = new Button { Text = "Export PNG", Left = 550, Top = 8, Width = 90 };
            btnPDF = new Button { Text = "Export PDF", Left = 644, Top = 8, Width = 90 };
            lblInfo = new Label { Left = 744, Top = 12, Width = 490, AutoSize = false, AutoEllipsis = true };
            pnlTop.Controls.AddRange(new Control[] { lblKind, cboKind, btnDesigner, btnSave, btnLoad, btnPNG, btnPDF,
                lblInfo });

            PivotGrid = new TsgcWinFormsPivotGrid { Dock = DockStyle.Top, Height = 250 };
            FieldList = new TsgcWinFormsPivotFieldList { Dock = DockStyle.Left, Width = 230 };
            FieldList.PivotGrid = PivotGrid;

            // the chart: the table link builds and owns the series
            Chart = new TsgcChart();
            Chart.Title.Text = "Sales and units by region and channel";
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

            Panel pnlRight = new Panel { Dock = DockStyle.Fill };
            pnlRight.Controls.Add(WinFormsChart);
#if !SGC_COMMUNITY
            // the field buttons: the bar layout of a field list on the same pivot grid
            FieldBar = new TFieldBar { Dock = DockStyle.Top, Height = 64 };
            FieldBar.Layout = TsgcPivotFieldListLayout.pvlBar;
            FieldBar.PivotGrid = PivotGrid;
            pnlRight.Controls.Add(FieldBar);
#endif
            pnlRight.Controls.Add(new Splitter { Dock = DockStyle.Top });
            pnlRight.Controls.Add(PivotGrid);
            Controls.Add(pnlRight);
            Controls.Add(new Splitter { Dock = DockStyle.Left });
            Controls.Add(FieldList);
            Controls.Add(pnlTop);

            for (int i = 0; i < Enum.GetValues(typeof(TsgcChartTableLinkKind)).Length; i++)
                cboKind.Items.Add(CS_KINDS[i]);

            DoLoadData();
            DoCreateLayout();

            TableLink = new TsgcChartTableLink();
            TableLink.Chart = Chart;
            TableLink.AxisX = "X";
#if !SGC_COMMUNITY
            // the chart view of the pivot result, named for the "charts" member of the layout
            ChartTable = new TsgcPivotChartTable();
            ChartTable.Name = "ChartTable";
            ChartTable.PivotGrid = PivotGrid;
            // a combo chart: Sales as columns, Units as lines on a secondary axis at the right
            TableLink.SeriesKind = TsgcChartTableLinkKind.tlkCombo;
            TableLink.Groups.Add().Name = "Sales";
            TsgcChartTableLinkGroup oGroup = TableLink.Groups.Add();
            oGroup.Name = "Units";
            oGroup.Kind = TsgcChartTableLinkKind.tlkLine;
            oGroup.SecondaryAxis = true;
            TableLink.Table = ChartTable;
            // Export PDF needs the sgcUIPDF bridge (sgcPDF)
            btnPDF.Enabled = TsgcUIPrint.PDFExportAvailable;
            lblInfo.Text = "Drag the field buttons above the chart, click a funnel to filter, open a field menu " +
                "to expand or collapse a field.";
            btnDesigner.Click += (s, e) => DoDesigner();
            btnSave.Click += (s, e) => DoSave();
            btnLoad.Click += (s, e) => DoLoad();
            btnPDF.Click += (s, e) => DoExportPDF();
#else
            // the Community edition: the link plots the plain pivot result, the
            // pivot chart controls are disabled and the label explains the limit
            TableLink.Table = PivotGrid;
            foreach (Control vControl in new Control[] { btnDesigner, btnSave, btnLoad, btnPDF })
                vControl.Enabled = false;
            lblInfo.Text = "Community edition: the field buttons, the chart designer, the pivot chart types and " +
                "the chart layout need the Registered edition";
#endif
            DoSyncControls();
            cboKind.SelectedIndexChanged += (s, e) => { if (!FSyncing) DoApplyKind(); };
            btnPNG.Click += (s, e) => DoExportPNG();
            FormClosed += (s, e) =>
            {
                // the link first: it unregisters itself as the chart settings provider
                TableLink.Dispose();
#if !SGC_COMMUNITY
                ChartTable.Dispose();
#endif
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
