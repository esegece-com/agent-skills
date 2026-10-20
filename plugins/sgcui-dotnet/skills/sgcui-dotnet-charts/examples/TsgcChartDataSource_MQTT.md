# TsgcChartDataSource_MQTT - Example

From the shipped demo `Charts\MQTTSensors\Program.cs`, trimmed to the parts that touch
`TsgcChartDataSource_MQTT`. Open the demo for the whole program.

```csharp
using System;
using System.Diagnostics;
using System.Drawing;
using System.Globalization;
using System.Windows.Forms;
using esegece.sgcCharts;
using esegece.sgcWebSockets;

        private readonly TsgcChartDataSource_MQTT dsTemperature;
        private readonly TsgcChartDataSource_MQTT dsHumidity;
        private readonly TsgcChartDataSource_MQTT dsPressure;
        private TsgcChartDataSource_MQTT DoCreateSource(TsgcChartSeries aSeries, string aTopic)
        {
            TsgcChartDataSource_MQTT oSource = new TsgcChartDataSource_MQTT();
            oSource.Throttle = 50;
            oSource.Series = aSeries;
            oSource.PayloadFormat = TsgcChartMQTTPayloadFormat.cpfNumber;
            oSource.TopicFilter = aTopic;
            oSource.Client = MQTT;
            return oSource;
        }
```
