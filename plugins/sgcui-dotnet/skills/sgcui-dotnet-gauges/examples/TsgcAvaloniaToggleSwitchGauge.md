# TsgcAvaloniaToggleSwitchGauge - Example

From the shipped demo `Gauges\GalleryAvalonia\Program.cs`, trimmed to the parts that touch
`TsgcAvaloniaToggleSwitchGauge`. Open the demo for the whole program.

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

        private void DoAddInput()
        {
            TextBlock vGroup = new TextBlock { Text = "Input: TsgcAvaloniaKnobGauge, TsgcAvaloniaSliderGauge, " +
                "TsgcAvaloniaToggleSwitchGauge, TsgcAvaloniaPushButtonGauge" };
            Canvas.SetLeft(vGroup, 16);
            Canvas.SetTop(vGroup, 612 - 41);
            pnlGauges.Children.Add(vGroup);
            gKnob = new TsgcAvaloniaKnobGauge { Title = "Volume", Detents = 11 };
            DoPlaceInput(gKnob, 32, 634, 150, 130);
            gSlider = new TsgcAvaloniaSliderGauge { Title = "Setpoint", Units = "%", Ticks = 11 };
            DoPlaceInput(gSlider, 200, 652, 300, 90);
            gSwitch = new TsgcAvaloniaToggleSwitchGauge { Title = "Pump" };
            DoPlaceInput(gSwitch, 520, 652, 150, 90);
            gButton = new TsgcAvaloniaPushButtonGauge { Title = "Start" };
            DoPlaceInput(gButton, 688, 652, 170, 90);
            lblInput = new TextBlock();
            DoPlaceInput(lblInput, 876, 652, 180, 90);
            foreach (TsgcAvaloniaCustomInputGauge oGauge in InputGauges())
                oGauge.OnChange = DoInputChange;
        }

        private TsgcAvaloniaToggleSwitchGauge gSwitch;
```
