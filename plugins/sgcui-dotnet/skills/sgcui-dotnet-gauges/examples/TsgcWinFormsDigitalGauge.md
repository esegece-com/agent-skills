# TsgcWinFormsDigitalGauge - Example

From the shipped demo `Gauges\HMIPanel\Program.cs`, trimmed to the parts that touch
`TsgcWinFormsDigitalGauge`. Open the demo for the whole program.

```csharp
using System;
using System.Collections.Generic;
using System.Diagnostics;
using System.Drawing;
using System.Drawing.Imaging;
using System.Globalization;
using System.IO;
using System.Runtime.InteropServices;
using System.Threading;
using System.Windows.Forms;
using esegece.sgcGauges;
using esegece.sgcUICore;

        private TsgcWinFormsDigitalGauge gFlowIn, gFlow1, gFlow2;
        private void DoCreateGauges()
        {
            gTank1 = DoAdd(new TsgcWinFormsLinearGauge { Title = "T-101 Feed tank", Units = "%", ValueFormat = "0",
                Orientation = TsgcGaugeOrientation.gloVertical }, 16, 56, 140, 310);
            gPump1 = DoAdd(new TsgcWinFormsLEDGauge { Title = "P-101 Transfer pump" }, 172, 56, 180, 100);
            gPress1 = DoAdd(new TsgcWinFormsRadialGauge { Title = "PT-101", Units = "bar", ValueFormat = "0.0" }, 172, 166, 180, 200);
            gTank2 = DoAdd(new TsgcWinFormsLinearGauge { Title = "T-102 Product tank", Units = "%", ValueFormat = "0",
                Orientation = TsgcGaugeOrientation.gloVertical }, 368, 56, 140, 310);
            gPump2 = DoAdd(new TsgcWinFormsLEDGauge { Title = "P-102 Outlet pump" }, 524, 56, 180, 100);
            gPress2 = DoAdd(new TsgcWinFormsRadialGauge { Title = "PT-102", Units = "bar", ValueFormat = "0.0" }, 524, 166, 180, 200);
            gFlowIn = DoAdd(new TsgcWinFormsDigitalGauge { Title = "FT-100 Inflow", Units = "m3/h", ValueFormat = "0.0",
                Digits = 5 }, 720, 56, 364, 96);
            gFlow1 = DoAdd(new TsgcWinFormsDigitalGauge { Title = "FT-101 Transfer", Units = "m3/h", ValueFormat = "0.0",
                Digits = 5 }, 720, 163, 364, 96);
            gFlow2 = DoAdd(new TsgcWinFormsDigitalGauge { Title = "FT-102 Outlet", Units = "m3/h", ValueFormat = "0.0",
                Digits = 5 }, 720, 270, 364, 96);
#if SGC_COMMUNITY
            lstAlarms = new ListBox { Location = new Point(16, 380 - 41), Size = new Size(1068, 186) };
            pnlGauges.Controls.Add(lstAlarms);
            DoShowAlarmList();
#else
            gAlarms = DoAdd(new TsgcWinFormsAnnunciatorGauge { Title = "Alarms", Columns = 4 }, 16, 380, 1068, 186);
            foreach (string vCaption in CS_ALARMS)
                gAlarms.Tiles.Add().Caption = vCaption;
            gAlarms.OnTileClick = (s, aIndex) =>
            {
                FTileClicks++;
                gAlarms.Acknowledge(aIndex);
                DoLog("Acknowledged: " + gAlarms.Tiles[aIndex].Caption);
            };
#endif
            foreach (TsgcWinFormsCustomGauge oGauge in new TsgcWinFormsCustomGauge[] { gTank1, gTank2, gPress1, gPress2 })
                oGauge.OnThreshold = DoGaugeThreshold;
        }

        private void DoSetupGauges()
        {
            foreach (TsgcWinFormsLinearGauge oTank in new[] { gTank1, gTank2 })
            {
                // level in percent, an amber zone at the bottom and a red one at the top
                TsgcGaugeScale oScale = oTank.Gauge.Scales[0];
                oScale.Minimum = 0;
                oScale.Maximum = 100;
                oScale.MajorInterval = 20;
                DoAddRange(oScale, 0, 10, CS_AMBER);
                DoAddRange(oScale, 90, 100, CS_RED);
                // the high level alarm at 90 %, cleared below 85 %
                TsgcGaugeThreshold oThreshold = oTank.Gauge.Thresholds.Add();
                oThreshold.Value = 90;
                oThreshold.Direction = TsgcGaugeThresholdDirection.gtdBoth;
                oThreshold.Hysteresis = 5;
                oThreshold.Color = CS_RED;
                oThreshold.ValueColor = CS_RED;
                // the low level warning: falls below 10 %, clears again at 15 %
                oThreshold = oTank.Gauge.Thresholds.Add();
                oThreshold.Value = 15;
                oThreshold.Direction = TsgcGaugeThresholdDirection.gtdBoth;
                oThreshold.Hysteresis = 5;
            }
            foreach (TsgcWinFormsRadialGauge oPress in new[] { gPress1, gPress2 })
            {
                // discharge pressures: 0 to 10 bar, the high pressure alarm at 8 bar
                TsgcGaugeScale oScale = oPress.Gauge.Scales[0];
                oScale.Minimum = 0;
                oScale.Maximum = 10;
                oScale.MajorInterval = 2;
                DoAddRange(oScale, 8, 10, CS_RED);
                TsgcGaugeThreshold oThreshold = oPress.Gauge.Thresholds.Add();
                oThreshold.Value = 8;
                oThreshold.Direction = TsgcGaugeThresholdDirection.gtdBoth;
                oThreshold.Hysteresis = 0.5;
                oThreshold.ValueColor = CS_RED;
            }
            // flows: 0 to 60 m3/h
            foreach (TsgcWinFormsDigitalGauge oFlow in new[] { gFlowIn, gFlow1, gFlow2 })
            {
                oFlow.Gauge.Scales[0].Minimum = 0;
                oFlow.Gauge.Scales[0].Maximum = 60;
            }
        }
```
