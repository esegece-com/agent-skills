# TsgcWpfAnnunciatorGauge - Example

From the shipped demo `Gauges\GalleryWpf\Program.cs`, trimmed to the parts that touch
`TsgcWpfAnnunciatorGauge`. Open the demo for the whole program.

```csharp
using System;
using System.Collections.Generic;
using System.Globalization;
using System.IO;
using System.Windows;
using System.Windows.Controls;
using System.Windows.Input;
using System.Windows.Media;
using System.Windows.Media.Imaging;
using System.Windows.Threading;
using esegece.sgcGauges;
using esegece.sgcUICore;

        private bool DoClickTile(TsgcWpfAnnunciatorGauge aGauge, int aIndex)
        {
            for (double y = 2; y < aGauge.ActualHeight; y += 4)
                for (double x = 2; x < aGauge.ActualWidth; x += 4)
                    if (aGauge.TileAt(x, y) == aIndex)
                    {
                        aGauge.OnTileClick(aGauge, aIndex);
                        return true;
                    }
            return false;
        }

        private TsgcWpfAnnunciatorGauge gAlarms;
        private void DoCreateGauges()
        {
            gRadial = new TsgcWpfRadialGauge { Title = "Speed", Units = "km/h", ValueFormat = "0" };
            DoAddGauge(gRadial, "Radial", "TsgcWpfRadialGauge", 16, 72, 200, 200);
            gRing = new TsgcWpfProgressRingGauge { Title = "Upload" };
            DoAddGauge(gRing, "Ring", "TsgcWpfProgressRingGauge", 232, 72, 200, 200);
#if !SGC_COMMUNITY
            gCompass = new TsgcWpfCompassGauge { Title = "Heading", TargetHeading = 45, ShowTarget = true };
            DoAddGauge(gCompass, "Compass", "TsgcWpfCompassGauge", 448, 72, 200, 200);
            gClock = new TsgcWpfClockGauge { Title = "Madrid" };
            DoAddGauge(gClock, "Clock", "TsgcWpfClockGauge", 664, 72, 200, 200);
            gVU = new TsgcWpfVUMeterGauge { Title = "Left channel", Units = "dB", ValueFormat = "0.0", PeakHold = true };
            DoAddGauge(gVU, "VU", "TsgcWpfVUMeterGauge", 880, 72, 204, 200);
#endif
            gLinear = new TsgcWpfLinearGauge { Title = "Sales against target", Units = "%",
                LinearStyle = TsgcGaugeLinearStyle.glsBullet };
            DoAddGauge(gLinear, "Linear", "TsgcWpfLinearGauge, bullet", 16, 308, 416, 110);
            gDigital = new TsgcWpfDigitalGauge { Title = "Mains frequency", Units = "Hz", ValueFormat = "0.00",
                Digits = 6 };
            DoAddGauge(gDigital, "Digital", "TsgcWpfDigitalGauge", 448, 308, 416, 110);
            gLED = new TsgcWpfLEDGauge { Title = "Overspeed" };
            DoAddGauge(gLED, "LED", "TsgcWpfLEDGauge", 880, 308, 204, 110);
            gLEDBar = new TsgcWpfLEDBarGauge { Title = "Signal", Segments = 20, PeakHold = true };
            DoAddGauge(gLEDBar, "LEDBar", "TsgcWpfLEDBarGauge", 16, 454, 416, 90);
#if !SGC_COMMUNITY
            gAlarms = new TsgcWpfAnnunciatorGauge { Title = "Alarms", Columns = 4 };
            string[] vCaptions = { "PUMP 1", "PUMP 2", "HIGH SPEED", "LOW PRESSURE", "FILTER", "DOOR OPEN", "POWER", "COMMS" };
            foreach (string vCaption in vCaptions)
                gAlarms.Tiles.Add().Caption = vCaption;
            gAlarms.Tiles[CS_TILE_PRESSURE].State = TsgcGaugeAnnunciatorState.gasAlarm;
            gAlarms.Tiles[4].State = TsgcGaugeAnnunciatorState.gasAdvisory;
            gAlarms.Tiles[5].State = TsgcGaugeAnnunciatorState.gasWarning;
            DoAddGauge(gAlarms, "Alarms", "TsgcWpfAnnunciatorGauge", 448, 454, 636, 150);
            gAlarms.OnTileClick = DoAlarmsTileClick;
#endif
            gRadial.OnThreshold = DoRadialThreshold;
            DoAddInput();
        }
```
