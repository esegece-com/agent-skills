# TsgcWinFormsAnnunciatorGauge - Example

From the shipped demo `Gauges\Gallery\Program.cs`, trimmed to the parts that touch
`TsgcWinFormsAnnunciatorGauge`. Open the demo for the whole program.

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

        private bool DoClickTile(TsgcWinFormsAnnunciatorGauge aGauge, int aIndex)
        {
            aGauge.Refresh();
            for (int y = 2; y < aGauge.ClientSize.Height; y += 4)
                for (int x = 2; x < aGauge.ClientSize.Width; x += 4)
                    if (aGauge.TileAt(x, y) == aIndex)
                    {
                        IntPtr vPoint = (IntPtr)((y << 16) | (x & 0xFFFF));
                        SendMessage(aGauge.Handle, 0x0201, (IntPtr)1, vPoint);
                        SendMessage(aGauge.Handle, 0x0202, IntPtr.Zero, vPoint);
                        return true;
                    }
            return false;
        }

        private TsgcWinFormsAnnunciatorGauge gAlarms;
        private void DoCreateGauges()
        {
            gRadial = new TsgcWinFormsRadialGauge { Title = "Speed", Units = "km/h", ValueFormat = "0" };
            DoAddGauge(gRadial, "Radial", "TsgcWinFormsRadialGauge", 16, 72, 200, 200);
            gRing = new TsgcWinFormsProgressRingGauge { Title = "Upload" };
            DoAddGauge(gRing, "Ring", "TsgcWinFormsProgressRingGauge", 232, 72, 200, 200);
#if !SGC_COMMUNITY
            gCompass = new TsgcWinFormsCompassGauge { Title = "Heading", TargetHeading = 45, ShowTarget = true };
            DoAddGauge(gCompass, "Compass", "TsgcWinFormsCompassGauge", 448, 72, 200, 200);
            gClock = new TsgcWinFormsClockGauge { Title = "Madrid" };
            DoAddGauge(gClock, "Clock", "TsgcWinFormsClockGauge", 664, 72, 200, 200);
            gVU = new TsgcWinFormsVUMeterGauge { Title = "Left channel", Units = "dB", ValueFormat = "0.0", PeakHold = true };
            DoAddGauge(gVU, "VU", "TsgcWinFormsVUMeterGauge", 880, 72, 204, 200);
#endif
            gLinear = new TsgcWinFormsLinearGauge { Title = "Sales against target", Units = "%",
                LinearStyle = TsgcGaugeLinearStyle.glsBullet };
            DoAddGauge(gLinear, "Linear", "TsgcWinFormsLinearGauge, bullet", 16, 308, 416, 110);
            gDigital = new TsgcWinFormsDigitalGauge { Title = "Mains frequency", Units = "Hz", ValueFormat = "0.00",
                Digits = 6 };
            DoAddGauge(gDigital, "Digital", "TsgcWinFormsDigitalGauge", 448, 308, 416, 110);
            gLED = new TsgcWinFormsLEDGauge { Title = "Overspeed" };
            DoAddGauge(gLED, "LED", "TsgcWinFormsLEDGauge", 880, 308, 204, 110);
            gLEDBar = new TsgcWinFormsLEDBarGauge { Title = "Signal", Segments = 20, PeakHold = true };
            DoAddGauge(gLEDBar, "LEDBar", "TsgcWinFormsLEDBarGauge", 16, 454, 416, 90);
#if !SGC_COMMUNITY
            gAlarms = new TsgcWinFormsAnnunciatorGauge { Title = "Alarms", Columns = 4 };
            string[] vCaptions = { "PUMP 1", "PUMP 2", "HIGH SPEED", "LOW PRESSURE", "FILTER", "DOOR OPEN", "POWER", "COMMS" };
            foreach (string vCaption in vCaptions)
                gAlarms.Tiles.Add().Caption = vCaption;
            gAlarms.Tiles[CS_TILE_PRESSURE].State = TsgcGaugeAnnunciatorState.gasAlarm;
            gAlarms.Tiles[4].State = TsgcGaugeAnnunciatorState.gasAdvisory;
            gAlarms.Tiles[5].State = TsgcGaugeAnnunciatorState.gasWarning;
            DoAddGauge(gAlarms, "Alarms", "TsgcWinFormsAnnunciatorGauge", 448, 454, 636, 150);
            gAlarms.OnTileClick = DoAlarmsTileClick;
#endif
            gRadial.OnThreshold = DoRadialThreshold;
            DoAddInput();
        }
```
