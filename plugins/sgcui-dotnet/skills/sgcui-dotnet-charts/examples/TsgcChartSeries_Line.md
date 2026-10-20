# TsgcChartSeries_Line - Example

From the shipped demo `Charts\MQTTSensors\Program.cs`, trimmed to the parts that touch
`TsgcChartSeries_Line`. Open the demo for the whole program.

```csharp
using System;
using System.Diagnostics;
using System.Drawing;
using System.Globalization;
using System.Windows.Forms;
using esegece.sgcCharts;
using esegece.sgcWebSockets;

        private readonly TsgcChartSeries_Line serTemperature;
        private readonly TsgcChartSeries_Line serHumidity;
        private readonly TsgcChartSeries_Line serPressure;
        public TFRMMQTTSensors(string aBroker, string aSnapshotFile)
        {
            Text = "sgcCharts .NET: MQTT sensors";
            ClientSize = new Size(1100, 640);
            StartPosition = FormStartPosition.CenterScreen;

            // ... top bar
            FlowLayoutPanel pnlTop = new FlowLayoutPanel();
            pnlTop.Dock = DockStyle.Top;
            pnlTop.Height = 36;
            pnlTop.Padding = new Padding(4);
            pnlTop.Controls.Add(new Label { Text = "Broker", AutoSize = true, Margin = new Padding(3, 7, 3, 0) });
            cbBroker = new ComboBox { Width = 260 };
            cbBroker.Items.Add("test.mosquitto.org:8080 (WebSocket)");
            cbBroker.Items.Add("127.0.0.1:1883 (TCP)");
            cbBroker.SelectedIndex = 0;
            if (aBroker != "")
                cbBroker.Text = aBroker;
            pnlTop.Controls.Add(cbBroker);
            Button btnConnect = new Button { Text = "Connect", Width = 90 };
            btnConnect.Click += (s, e) => DoConnect(cbBroker.Text);
            pnlTop.Controls.Add(btnConnect);
            Button btnDisconnect = new Button { Text = "Disconnect", Width = 90 };
            btnDisconnect.Click += (s, e) =>
            {
                FConnected = false;
                WSClient.Active = false;
                DoStatus("Disconnected");
            };
            pnlTop.Controls.Add(btnDisconnect);
            chkSimulate = new CheckBox { Text = "Simulate", AutoSize = true, Checked = true, Margin = new Padding(12, 6, 3, 0) };
            pnlTop.Controls.Add(chkSimulate);
            lblStatus = new Label { AutoSize = true, Margin = new Padding(12, 7, 3, 0), Text = "Disconnected" };
            pnlTop.Controls.Add(lblStatus);

            // ... chart: X is the time the value arrived (PayloadFormat cpfNumber uses Now)
            Chart = new TsgcChart();
            Chart.Title.Text = "MQTT sensors";
            Chart.Axes.Find("X").AxisType = TsgcChartAxisType.catDateTime;
            Chart.Axes.Find("Y").Title = "Temperature (C) / Humidity (%)";
            // ... pressure has its own scale on the right
            TsgcChartAxis oAxis = Chart.Axes.Add();
            oAxis.Name = "Pressure";
            oAxis.Position = TsgcChartAxisPosition.capRight;
            oAxis.Title = "Pressure (hPa)";
            oAxis.GridVisible = false;
            // ... show the last 30 seconds
            Chart.TimeWindow = 30;
            serTemperature = new TsgcChartSeries_Line { Chart = Chart, Title = "Temperature" };
            serHumidity = new TsgcChartSeries_Line { Chart = Chart, Title = "Humidity" };
            serPressure = new TsgcChartSeries_Line { Chart = Chart, Title = "Pressure" };
            serPressure.AxisY = "Pressure";

            WinFormsChart = new TsgcWinFormsChart();
            WinFormsChart.Dock = DockStyle.Fill;
            WinFormsChart.Chart = Chart;
            Controls.Add(WinFormsChart);
            Controls.Add(pnlTop);

            // ... sgcWebSockets: the MQTT protocol on a WebSocket client. The events
            // arrive on a background thread; the data sources append under the chart
            // lock, so only the status label is marshalled to the UI thread.
            WSClient = new TsgcWebSocketClient();
            WSClient.OnDisconnect += (c, aCode) =>
            {
                FConnected = false;
                DoStatus("Disconnected");
            };
            WSClient.OnError += (c, aError) => DoStatus("Error: " + aError);
            MQTT = new TsgcWSProtocol_MQTT_Client();
            MQTT.Client = WSClient;
            MQTT.OnMQTTConnect += (c, aSession, aReasonCode, aReasonName, aProperties) =>
            {
                FConnected = true;
                MQTT.Subscribe(CS_TOPIC_FILTER);
                DoStatus("Connected to " + WSClient.Host + ":" + WSClient.Port + ", subscribed to " +
                    CS_TOPIC_FILTER);
            };

            // ... one data source per topic, every payload is a plain number
            dsTemperature = DoCreateSource(serTemperature, CS_TOPIC_TEMPERATURE);
            dsHumidity = DoCreateSource(serHumidity, CS_TOPIC_HUMIDITY);
            dsPressure = DoCreateSource(serPressure, CS_TOPIC_PRESSURE);

            tmrSimulate = new Timer { Interval = 100, Enabled = true };
            tmrSimulate.Tick += OnSimulate;
            chkSimulate.CheckedChanged += (s, e) => tmrSimulate.Enabled = chkSimulate.Checked;

            FSnapshotFile = aSnapshotFile;
            tmrSnapshot = new Timer { Interval = 250 };
            tmrSnapshot.Tick += OnSnapshot;
            tmrSnapshot.Enabled = FSnapshotFile != "";
        }
```
