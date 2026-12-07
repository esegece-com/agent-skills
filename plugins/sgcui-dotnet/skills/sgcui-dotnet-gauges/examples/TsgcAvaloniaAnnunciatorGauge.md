# TsgcAvaloniaAnnunciatorGauge - Example

From the shipped demo `Gauges\GalleryAvalonia\Program.cs`, trimmed to the parts that touch
`TsgcAvaloniaAnnunciatorGauge`. Open the demo for the whole program.

```csharp
using System;
using System.Collections.Generic;
using System.Globalization;
using System.IO;
using Avalonia;
using Avalonia.Controls;
using Avalonia.Controls.ApplicationLifetimes;
using Avalonia.Input;
using Avalonia.Layout;
using Avalonia.Media;
using Avalonia.Media.Imaging;
using Avalonia.Themes.Fluent;
using Avalonia.Threading;
using esegece.sgcGauges;
using esegece.sgcUICore;

        private bool DoClickTile(TsgcAvaloniaAnnunciatorGauge aGauge, int aIndex)
        {
            for (double y = 2; y < aGauge.Bounds.Height; y += 4)
                for (double x = 2; x < aGauge.Bounds.Width; x += 4)
                    if (aGauge.TileAt(x, y) == aIndex)
                    {
                        aGauge.OnTileClick(aGauge, aIndex);
                        return true;
                    }
            return false;
        }

        private TsgcAvaloniaAnnunciatorGauge gAlarms;
        private void DoCreateGauges()
        {
            gRadial = new TsgcAvaloniaRadialGauge { Title = "Speed", Units = "km/h", ValueFormat = "0" };
            DoAddGauge(gRadial, "Radial", "TsgcAvaloniaRadialGauge", 16, 72, 200, 200);
            gRing = new TsgcAvaloniaProgressRingGauge { Title = "Upload" };
            DoAddGauge(gRing, "Ring", "TsgcAvaloniaProgressRingGauge", 232, 72, 200, 200);
#if !SGC_COMMUNITY
            gCompass = new TsgcAvaloniaCompassGauge { Title = "Heading", TargetHeading = 45, ShowTarget = true };
            DoAddGauge(gCompass, "Compass", "TsgcAvaloniaCompassGauge", 448, 72, 200, 200);
            gClock = new TsgcAvaloniaClockGauge { Title = "Madrid" };
            DoAddGauge(gClock, "Clock", "TsgcAvaloniaClockGauge", 664, 72, 200, 200);
            gVU = new TsgcAvaloniaVUMeterGauge { Title = "Left channel", Units = "dB", ValueFormat = "0.0", PeakHold = true };
            DoAddGauge(gVU, "VU", "TsgcAvaloniaVUMeterGauge", 880, 72, 204, 200);
#endif
            gLinear = new TsgcAvaloniaLinearGauge { Title = "Sales against target", Units = "%",
                LinearStyle = TsgcGaugeLinearStyle.glsBullet };
            DoAddGauge(gLinear, "Linear", "TsgcAvaloniaLinearGauge, bullet", 16, 308, 416, 110);
            gDigital = new TsgcAvaloniaDigitalGauge { Title = "Mains frequency", Units = "Hz", ValueFormat = "0.00",
                Digits = 6 };
            DoAddGauge(gDigital, "Digital", "TsgcAvaloniaDigitalGauge", 448, 308, 416, 110);
            gLED = new TsgcAvaloniaLEDGauge { Title = "Overspeed" };
            DoAddGauge(gLED, "LED", "TsgcAvaloniaLEDGauge", 880, 308, 204, 110);
            gLEDBar = new TsgcAvaloniaLEDBarGauge { Title = "Signal", Segments = 20, PeakHold = true };
            DoAddGauge(gLEDBar, "LEDBar", "TsgcAvaloniaLEDBarGauge", 16, 454, 416, 90);
#if !SGC_COMMUNITY
            gAlarms = new TsgcAvaloniaAnnunciatorGauge { Title = "Alarms", Columns = 4 };
            string[] vCaptions = { "PUMP 1", "PUMP 2", "HIGH SPEED", "LOW PRESSURE", "FILTER", "DOOR OPEN", "POWER", "COMMS" };
            foreach (string vCaption in vCaptions)
                gAlarms.Tiles.Add().Caption = vCaption;
            gAlarms.Tiles[CS_TILE_PRESSURE].State = TsgcGaugeAnnunciatorState.gasAlarm;
            gAlarms.Tiles[4].State = TsgcGaugeAnnunciatorState.gasAdvisory;
            gAlarms.Tiles[5].State = TsgcGaugeAnnunciatorState.gasWarning;
            DoAddGauge(gAlarms, "Alarms", "TsgcAvaloniaAnnunciatorGauge", 448, 454, 636, 150);
            gAlarms.OnTileClick = DoAlarmsTileClick;
#endif
            gRadial.OnThreshold = DoRadialThreshold;
            DoAddInput();
        }
```
