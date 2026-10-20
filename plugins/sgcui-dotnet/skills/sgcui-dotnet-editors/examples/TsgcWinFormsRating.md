# TsgcWinFormsRating - Example

From the shipped demo `Suite\ERP\Modules\ErpModProviders.cs`, trimmed to the parts that touch
`TsgcWinFormsRating`. Open the demo for the whole program.

```csharp
using System;
using System.Collections.Generic;
using System.Data;
using System.Drawing;
using System.Globalization;
using System.IO;
using System.Runtime.InteropServices;
using System.Windows.Forms;
using esegece.sgcUICore;
using esegece.sgcGrid;
using esegece.sgcEditors;
using esegece.sgcCharts;
using esegece.sgcMaps.WinForms;

//    TsgcWinFormsRating shows the rating of the selected provider;
        private readonly TsgcWinFormsRating FRating;
        public ErpModProviders()
        {
            Font = new Font("Segoe UI", 9.75f);
            Padding = new Padding(24, 4, 24, 20);
            DoComputePurchases();
            // grid card (docked last: added first)
            Panel oGridCard = DoCard(this, DockStyle.Fill, 0, "");
            // bottom: purchases chart
            FBottom = new Panel { Dock = DockStyle.Bottom, Height = 250, Padding = new Padding(0, 16, 0, 0) };
            Controls.Add(FBottom);
            Panel oCard = DoCard(FBottom, DockStyle.Fill, 0, "Purchases by provider, last 12 months (k EUR)");
            FChart = new TsgcChart();
            FChart.Title.Visible = false;
            FChart.Legend.Visible = false;
            FChart.Margins.Left = 4;
            FChart.Margins.Top = 0;
            FChart.Margins.Right = 12;
            FChart.Margins.Bottom = 4;
            FChart.Interaction.WheelZoom = false;
            FChart.Interaction.BoxZoom = false;
            FChart.Interaction.Pan = false;
            FChart.Interaction.Crosshair = false;
            FWinChart = new TsgcWinFormsChart { Dock = DockStyle.Fill };
            FWinChart.Chart = FChart;
            oCard.Controls.Add(FWinChart);
            FWinChart.BringToFront();
            FChart.Axes[0].AxisType = TsgcChartAxisType.catCategory;
            FChart.Axes[0].GridVisible = false;
            FChart.Axes[0].MinTickSpacing = 10;
            FChart.Axes[1].LabelFormat = "#,##0";
            FSeries = new TsgcChartSeries_Bar();
            FSeries.Title = "Purchases (k EUR)";
            FSeries.BarWidthPercent = 62;
            FSeries.Chart = FChart;
            // right column: detail card and map
            FSide = new Panel { Dock = DockStyle.Right, Width = 360, Padding = new Padding(16, 0, 0, 0) };
            Controls.Add(FSide);
            Panel oMapCard = DoCard(FSide, DockStyle.Fill, 0, "Provider locations");
            Panel oGap = new Panel { Dock = DockStyle.Top, Height = 16 };
            FGaps.Add(oGap);
            FSide.Controls.Add(oGap);
            oCard = DoCard(FSide, DockStyle.Top, 214, "");
            FLblName = DoLabel(oCard, 18, 16, 300, "");
            FLblName.Font = new Font("Segoe UI", 12f, FontStyle.Bold);
            FLblName.Height = 26;
            FLblSub = DoLabel(oCard, 18, 44, 300, "");
            FRating = new TsgcWinFormsRating();
            FRating.SetBounds(16, 74, 124, 26);
            FRating.Count = 5;
            FRating.Precision = TsgcEditorRatingPrecision.erpWhole;
            FRating.GlyphSize = 20;
            // display only: OnChange puts the rating of the provider back
            FRating.OnChange = OnRatingChange;
            oCard.Controls.Add(FRating);
            FLblInfoCaps = DoLabel(oCard, 18, 108, 84, "Contact\nE-mail\nProducts\nPurchases");
            FLblInfoCaps.Height = 84;
            FLblInfoCaps.AutoEllipsis = false;
            FLblInfo = DoLabel(oCard, 104, 108, 236, "");
            FLblInfo.Height = 84;
            FLblInfo.AutoEllipsis = false;
            FMap = new SgcMapControl { Dock = DockStyle.Fill };
            oMapCard.Controls.Add(FMap);
            FMap.BringToFront();
            FMap.Options.ShowScaleBar = false;
            FMap.Options.ShowZoomControls = false;
            FMap.SizeChanged += (s, e) => DoFitMap();
            // OpenStreetMap: the CARTO basemaps now answer "API key required"
            FMap.Layers.Clear();
            esegece.sgcMaps.Layer oLayer = FMap.Layers.Add();
            oLayer.Name = "OpenStreetMap";
            oLayer.Provider = esegece.sgcMaps.TileProvider.OpenStreetMap;
            oLayer.IsBaseLayer = true;
            oLayer.CacheFolder = Path.Combine(Path.GetTempPath(), "sgcUIERP_tiles", "osm");
            oLayer.Visible = true;
            // filter bar
            FBar = new Panel { Dock = DockStyle.Top, Height = 56 };
            Controls.Add(FBar);
            FLblCategory = DoLabel(FBar, 0, 18, 64, "Category");
            FCboCategory = new ComboBox { DropDownStyle = ComboBoxStyle.DropDownList };
            FCboCategory.SetBounds(66, 14, 160, 25);
            FBar.Controls.Add(FCboCategory);
            SortedSet<string> vList = new SortedSet<string>(StringComparer.OrdinalIgnoreCase);
            foreach (ErpProvider o in ErpData.Instance.Providers)
                vList.Add(o.Category.Name);
            FCboCategory.Items.Add(CS_ALL);
            foreach (string s in vList)
                FCboCategory.Items.Add(s);
            FCboCategory.SelectedIndex = 0;
            FCboCategory.SelectedIndexChanged += (s, e) => DoApplyFilter();
            FLblLead = DoLabel(FBar, 250, 18, 70, "Lead time");
            int vMax = 0;
            foreach (ErpProvider o in ErpData.Instance.Providers)
                vMax = Math.Max(vMax, o.LeadDays);
            FSlider = new TsgcWinFormsRangeSlider();
            FSlider.SetBounds(322, 8, 260, 40);
            FSlider.RangeMode = true;
            FSlider.Min = 0;
            FSlider.Max = vMax + 2;
            FSlider.Step = 1;
            FSlider.Value = 0;
            FSlider.EndValue = vMax + 2;
            FSlider.ShowValueTip = true;
            FSlider.OnChange = (s) => DoApplyFilter();
            FBar.Controls.Add(FSlider);
            FLblLeadValue = DoLabel(FBar, 592, 18, 120, "");
            FLblCount = DoLabel(FBar, 0, 18, 300, "");
            FLblCount.TextAlign = ContentAlignment.TopRight;
            FBar.Resize += (s, e) => FLblCount.Left = FBar.ClientSize.Width - FLblCount.Width;
            DoBuildGrid(oGridCard);
            oGridCard.Parent.BringToFront();
            // dock order as the Delphi aligns: bar, bottom chart (full width), side column, grid
            Controls.SetChildIndex(FBottom, 2);
            FSource = new TsgcGridSource_DataSet();
            FSource.AutoColumns = false;
            FSource.KeyField = "Id";
            FSource.Grid = FGrid;
            FData = ErpData.Instance.NewProvidersTable();
            DoLoadChart();
            DoLoadMap();
            DoApplyFilter();
        }
```
