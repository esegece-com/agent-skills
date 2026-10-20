# TsgcChartSeries_Candlestick - Example

From the shipped demo `Charts\BinanceLive\Program.cs`, trimmed to the parts that touch
`TsgcChartSeries_Candlestick`. Open the demo for the whole program.

```csharp
using System;
using System.Diagnostics;
using System.Drawing;
using System.IO;
using System.Windows.Forms;
using esegece.sgcCharts;
using esegece.sgcUICore;
using esegece.sgcWebSockets;

        private readonly TsgcChartSeries_Candlestick serCandles;
        public TFRMBinanceLive(string aSnapshotFile)
        {
            Text = "sgcCharts .NET: Binance live";
            ClientSize = new Size(1100, 760);
            StartPosition = FormStartPosition.CenterScreen;

            // ... top bar
            FlowLayoutPanel pnlTop = new FlowLayoutPanel();
            pnlTop.Dock = DockStyle.Top;
            pnlTop.Height = 36;
            pnlTop.Padding = new Padding(4);
            pnlTop.Controls.Add(new Label { Text = "Symbol", AutoSize = true, Margin = new Padding(3, 7, 3, 0) });
            cbSymbol = new ComboBox { Width = 110 };
            cbSymbol.Items.AddRange(new object[] { "BTCUSDT", "ETHUSDT" });
            cbSymbol.SelectedIndex = 0;
            pnlTop.Controls.Add(cbSymbol);
            pnlTop.Controls.Add(new Label { Text = "Interval", AutoSize = true, Margin = new Padding(9, 7, 3, 0) });
            cbInterval = new ComboBox { Width = 60, DropDownStyle = ComboBoxStyle.DropDownList };
            cbInterval.Items.AddRange(new object[] { "1m", "5m" });
            cbInterval.SelectedIndex = 0;
            pnlTop.Controls.Add(cbInterval);
            Button btnConnect = new Button { Text = "Connect", Width = 90 };
            btnConnect.Click += (s, e) => DoConnect();
            pnlTop.Controls.Add(btnConnect);
            Button btnDisconnect = new Button { Text = "Disconnect", Width = 90 };
            btnDisconnect.Click += (s, e) =>
            {
                FConnected = false;
                WSClient.Active = false;
                DoStatus("Disconnected");
            };
            pnlTop.Controls.Add(btnDisconnect);
            lblStatus = new Label { AutoSize = true, Margin = new Padding(12, 7, 3, 0), Text = "Disconnected" };
            pnlTop.Controls.Add(lblStatus);

            // ... candles on top, the last 60 seconds of trades below
            Chart = new TsgcChart();
            Chart.Axes.Find("X").AxisType = TsgcChartAxisType.catDateTime;
            Chart.Axes.Find("Y").Title = "Price (USDT)";
            serCandles = new TsgcChartSeries_Candlestick { Chart = Chart };
            ChartTrades = new TsgcChart();
            ChartTrades.Axes.Find("X").AxisType = TsgcChartAxisType.catDateTime;
            ChartTrades.Axes.Find("Y").Title = "Last trade";
            // ... TimeWindow is in seconds
            ChartTrades.TimeWindow = 60;
            serTrades = new TsgcChartSeries_Line { Chart = ChartTrades };

            SplitContainer oSplit = new SplitContainer();
            oSplit.Dock = DockStyle.Fill;
            oSplit.Orientation = Orientation.Horizontal;
            WinFormsChart = new TsgcWinFormsChart { Dock = DockStyle.Fill, Chart = Chart };
            WinFormsTrades = new TsgcWinFormsChart { Dock = DockStyle.Fill, Chart = ChartTrades };
            oSplit.Panel1.Controls.Add(WinFormsChart);
            oSplit.Panel2.Controls.Add(WinFormsTrades);
            Controls.Add(oSplit);
            Controls.Add(pnlTop);
            oSplit.SplitterDistance = 460;

            // ... sgcWebSockets: the Binance API sets the stream URL before connecting.
            // The events arrive on a background thread; the data sources append under
            // the chart lock, so only the status label is marshalled to the UI thread.
            WSClient = new TsgcWebSocketClient();
            WSClient.OnConnect += c =>
            {
                FConnected = true;
                dsKLine.Subscribe();
                dsTrade.Subscribe();
                DoStatus("Streaming " + dsKLine.Symbol + " klines and trades");
            };
            WSClient.OnDisconnect += (c, aCode) =>
            {
                FConnected = false;
                DoStatus("Disconnected");
            };
            WSClient.OnError += (c, aError) => DoStatus("Error: " + aError);
            Binance = new TsgcWSAPI_Binance();
            Binance.Client = WSClient;

            dsKLine = new TsgcChartDataSource_Binance { Throttle = 100, Series = serCandles };
            dsKLine.Stream = TsgcChartBinanceStream.cbsKLine;
            dsKLine.API = Binance;
            dsTrade = new TsgcChartDataSource_Binance { Throttle = 100, Series = serTrades };
            dsTrade.Stream = TsgcChartBinanceStream.cbsTrade;
            dsTrade.API = Binance;
            DoReadSelection();

            cbSymbol.SelectedIndexChanged += (s, e) => DoSelectionChange();
            cbInterval.SelectedIndexChanged += (s, e) => DoSelectionChange();

            FSnapshotFile = aSnapshotFile;
            tmrSnapshot = new Timer { Interval = 250 };
            tmrSnapshot.Tick += OnSnapshot;
            tmrSnapshot.Enabled = FSnapshotFile != "";
        }
```
