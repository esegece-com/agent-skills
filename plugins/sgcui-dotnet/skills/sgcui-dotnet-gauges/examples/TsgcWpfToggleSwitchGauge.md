# TsgcWpfToggleSwitchGauge - Example

From the shipped demo `Gauges\GalleryWpf\Program.cs`, trimmed to the parts that touch
`TsgcWpfToggleSwitchGauge`. Open the demo for the whole program.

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

        private void DoAddInput()
        {
            TextBlock vGroup = new TextBlock
            {
                Text = "Input: TsgcWpfKnobGauge, TsgcWpfSliderGauge, TsgcWpfToggleSwitchGauge, TsgcWpfPushButtonGauge"
            };
            Canvas.SetLeft(vGroup, 16);
            Canvas.SetTop(vGroup, 571);
            pnlGauges.Children.Add(vGroup);
            gKnob = new TsgcWpfKnobGauge { Title = "Volume", Detents = 11 };
            DoPlaceInput(gKnob, 16, 22, 150, 130);
            gSlider = new TsgcWpfSliderGauge { Title = "Setpoint", Units = "%", Ticks = 11 };
            DoPlaceInput(gSlider, 184, 40, 300, 90);
            gSwitch = new TsgcWpfToggleSwitchGauge { Title = "Pump" };
            DoPlaceInput(gSwitch, 504, 40, 150, 90);
            gButton = new TsgcWpfPushButtonGauge { Title = "Start" };
            DoPlaceInput(gButton, 672, 40, 170, 90);
            lblInput = new TextBlock { Width = 180, Height = 90 };
            Canvas.SetLeft(lblInput, 876);
            Canvas.SetTop(lblInput, 611);
            pnlGauges.Children.Add(lblInput);
            foreach (TsgcWpfCustomInputGauge oGauge in InputGauges())
                oGauge.OnChange = DoInputChange;
        }

        private TsgcWpfToggleSwitchGauge gSwitch;
```
