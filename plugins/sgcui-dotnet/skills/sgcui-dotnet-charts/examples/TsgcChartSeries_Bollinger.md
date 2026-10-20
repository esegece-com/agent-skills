# TsgcChartSeries_Bollinger - Example

From the shipped demo `Suite\Markets\Modules\MktModChart.cs`, trimmed to the parts that touch
`TsgcChartSeries_Bollinger`. Open the demo for the whole program.

```csharp
using System;
using System.Collections.Generic;
using System.Drawing;
using System.Windows.Forms;
using esegece.sgcCharts;
using esegece.sgcEditors;
using esegece.sgcToolbar;
using esegece.sgcUICore;
using sgcUIDemo;

        private TsgcChartSeries_Bollinger FBoll;
        private void DoBuildChart(Control aParent)
        {
            FChart = new TsgcChart();
            FChart.BeginUpdate();
            try
            {
                FChart.Title.Visible = false;
                FChart.Legend.Position = TsgcChartLegendPosition.clpTop;
                FChart.Margins.Left = 4;
                FChart.Margins.Top = 4;
                FChart.Margins.Right = 4;
                FChart.Margins.Bottom = 4;
                FChart.MaxFPS = 30;
                FChart.Interaction.ZoomMode = TsgcChartZoomMode.czmX;
                FChart.Interaction.Crosshair = true;
                FChart.Interaction.Tooltip = true;
                FChart.Interaction.WheelZoom = true;
                FChart.Interaction.BoxZoom = true;
                FChart.Interaction.Pan = true;
                FChart.Axes.Clear();
                FChart.Panes.Clear();
                DoPane("Price", 60);
                DoPane("Volume", 14);
                DoPane("RSI", 18);
                DoPane("MACD", 18);
                TsgcChartAxis oAxis = FChart.Axes.Add();
                oAxis.Name = "X";
                oAxis.AxisType = TsgcChartAxisType.catCategory;
                oAxis.Position = TsgcChartAxisPosition.capBottom;
                oAxis.GridVisible = false;
                oAxis.MinTickSpacing = 70;
                DoAxis("Price", "Price", "0.00");
                DoAxis("Volume", "Volume", "#,##0");
                DoAxis("RSI", "RSI", "0");
                DoAxis("MACD", "MACD", "0.00");

                FCandles = new TsgcChartSeries_Candlestick();
                FCandles.Chart = FChart;
                FCandles.AxisX = "X";
                FCandles.AxisY = "Price";
                FCandles.Capacity = CS_MAX_BARS + 16;
                FCandles.LastValueMarker.Visible = true;
                FCandles.BidAskBand.Visible = true;

                FOHLC = new TsgcChartSeries_OHLC();
                FOHLC.Chart = FChart;
                FOHLC.AxisX = "X";
                FOHLC.AxisY = "Price";
                FOHLC.Capacity = CS_MAX_BARS + 16;
                FOHLC.ShowInLegend = false;
                FOHLC.Visible = false;

                FBoll = new TsgcChartSeries_Bollinger();
                FBoll.Chart = FChart;
                FBoll.Title = "BB (20, 2)";
                FBoll.AxisX = "X";
                FBoll.AxisY = "Price";
                FBoll.Source = FCandles;
                FBoll.Color = CS_COLOR_BOLL;

                FSMA = new TsgcChartSeries_SMA();
                FSMA.Chart = FChart;
                FSMA.Title = "SMA 20";
                FSMA.AxisX = "X";
                FSMA.AxisY = "Price";
                FSMA.Source = FCandles;
                FSMA.Period = 20;
                FSMA.Color = CS_COLOR_SMA;
                FSMA.LineWidth = 1.5;

                FEMA = new TsgcChartSeries_EMA();
                FEMA.Chart = FChart;
                FEMA.Title = "EMA 50";
                FEMA.AxisX = "X";
                FEMA.AxisY = "Price";
                FEMA.Source = FCandles;
                FEMA.Period = 50;
                FEMA.Color = CS_COLOR_EMA;
                FEMA.LineWidth = 1.5;

                for (int i = 0; i <= 2; i++)
                {
                    FCmp[i] = new TsgcChartSeries_Line();
                    FCmp[i].Chart = FChart;
                    FCmp[i].AxisX = "X";
                    FCmp[i].AxisY = "Price";
                    FCmp[i].Color = DoAlpha(CS_COMPARE_COLORS[i], 210);
                    FCmp[i].LineWidth = 1.25;
                    FCmp[i].Visible = false;
                    FCmp[i].ShowInLegend = false;
                }

                FVolume = new TsgcChartSeries_Volume();
                FVolume.Chart = FChart;
                FVolume.Title = "Volume";
                FVolume.ShowInLegend = false;
                FVolume.AxisX = "X";
                FVolume.AxisY = "Volume";
                FVolume.Source = FCandles;

                FRSI = new TsgcChartSeries_RSI();
                FRSI.Chart = FChart;
                FRSI.Title = "RSI 14";
                FRSI.AxisX = "X";
                FRSI.AxisY = "RSI";
                FRSI.Source = FCandles;
                FRSI.Color = CS_COLOR_RSI;

                FMACD = new TsgcChartSeries_MACD();
                FMACD.Chart = FChart;
                FMACD.Title = "MACD (12, 26, 9)";
                FMACD.AxisX = "X";
                FMACD.AxisY = "MACD";
                FMACD.Source = FCandles;
                FMACD.Color = CS_COLOR_EMA;
                FMACD.SignalColor = CS_COLOR_SMA;
            }
            finally
            {
                FChart.EndUpdate();
            }
            FVCLChart = new TsgcWinFormsChart { Dock = DockStyle.Fill };
            DoAdd(aParent, FVCLChart);
            FVCLChart.Chart = FChart;
            DoSetPanes();
            DoSetIndicators();
        }
```
