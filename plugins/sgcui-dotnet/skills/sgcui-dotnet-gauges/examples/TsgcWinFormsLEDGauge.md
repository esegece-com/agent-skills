# TsgcWinFormsLEDGauge - Example

From the shipped demo `Gauges\HMIPanel\Program.cs`, trimmed to the parts that touch
`TsgcWinFormsLEDGauge`. Open the demo for the whole program.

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

        private TsgcWinFormsLEDGauge gPump1, gPump2;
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

        private static void DoShowPump(TsgcWinFormsLEDGauge aLED, bool aRunning, bool aTripped)
        {
            // green while running, off while stopped, blinking red while tripped
            aLED.OnColor = aTripped ? CS_RED : CS_GREEN;
            aLED.Blink = aTripped;
            aLED.Active = aTripped || aRunning;
        }
```
