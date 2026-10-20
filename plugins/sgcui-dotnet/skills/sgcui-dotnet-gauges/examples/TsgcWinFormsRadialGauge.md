# TsgcWinFormsRadialGauge - Example

From the shipped demo `Gauges\MQTTLive\Program.cs`, trimmed to the parts that touch
`TsgcWinFormsRadialGauge`. Open the demo for the whole program.

```csharp
using System;
using System.Collections.Generic;
using System.Diagnostics;
using System.Drawing;
using System.Drawing.Imaging;
using System.Globalization;
using System.IO;
using System.Threading;
using System.Windows.Forms;
using esegece.sgcGauges;
using esegece.sgcUICore;
using esegece.sgcWebSockets;

        private TsgcWinFormsRadialGauge gPressure;
        private TsgcWinFormsRadialGauge gFlow;
        private void DoCreateGauges()
        {
            gTemperature = DoAdd(0, new TsgcWinFormsLinearGauge { Title = "Temperature", Units = "C", ValueFormat = "0.0",
                LinearStyle = TsgcGaugeLinearStyle.glsThermometer, Orientation = TsgcGaugeOrientation.gloVertical }, 16, 16, 140, 400);
            gTemperature.Scales[0].Minimum = -10;
            gTemperature.Scales[0].Maximum = 50;
            gHumidity = DoAdd(1, new TsgcWinFormsProgressRingGauge { Title = "Humidity" }, 172, 16, 200, 200);
            gPressure = DoAdd(2, new TsgcWinFormsRadialGauge { Title = "Pressure", Units = "hPa", ValueFormat = "0.0" },
                388, 16, 200, 200);
            gPressure.Scales[0].Minimum = 950;
            gPressure.Scales[0].Maximum = 1050;
            gPressure.Scales[0].MajorInterval = 20;
            gFlow = DoAdd(5, new TsgcWinFormsRadialGauge { Title = "Flow", Units = "l/min", ValueFormat = "0.0",
                RadialStyle = TsgcGaugeRadialStyle.grsHalf }, 604, 16, 200, 200);
            gCO2 = DoAdd(3, new TsgcWinFormsLEDBarGauge { Title = "CO2 (ppm)", Segments = 20 }, 172, 232, 416, 90);
            gCO2.Scales[0].Minimum = 400;
            gCO2.Scales[0].Maximum = 2000;
            DoAddRange(gCO2.Scales[0], 400, 1000, CS_GREEN);
            DoAddRange(gCO2.Scales[0], 1000, 1400, CS_AMBER);
            DoAddRange(gCO2.Scales[0], 1400, 2000, CS_RED);
            gPower = DoAdd(4, new TsgcWinFormsDigitalGauge { Title = "Power", Units = "kW", ValueFormat = "0.00", Digits = 6 },
                172, 334, 416, 90);
        }
```
