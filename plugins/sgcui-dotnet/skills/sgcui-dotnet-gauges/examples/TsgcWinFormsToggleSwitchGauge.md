# TsgcWinFormsToggleSwitchGauge - Example

From the shipped demo `Gauges\Gallery\Program.cs`, trimmed to the parts that touch
`TsgcWinFormsToggleSwitchGauge`. Open the demo for the whole program.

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

        private void DoAddInput()
        {
            GroupBox grpInput = new GroupBox { Text = " Input: TsgcWinFormsKnobGauge, TsgcWinFormsSliderGauge, " +
                "TsgcWinFormsToggleSwitchGauge, TsgcWinFormsPushButtonGauge ", Location = new Point(16, 612 - 41),
                Size = new Size(1068, 160) };
            gKnob = new TsgcWinFormsKnobGauge { Title = "Volume", Detents = 11, Location = new Point(16, 22),
                Size = new Size(150, 130) };
            gSlider = new TsgcWinFormsSliderGauge { Title = "Setpoint", Units = "%", Ticks = 11,
                Location = new Point(184, 40), Size = new Size(300, 90) };
            gSwitch = new TsgcWinFormsToggleSwitchGauge { Title = "Pump", Location = new Point(504, 40),
                Size = new Size(150, 90) };
            gButton = new TsgcWinFormsPushButtonGauge { Title = "Start", Location = new Point(672, 40),
                Size = new Size(170, 90) };
            lblInput = new Label { Location = new Point(860, 40), Size = new Size(180, 90) };
            grpInput.Controls.AddRange(new Control[] { gKnob, gSlider, gSwitch, gButton, lblInput });
            pnlGauges.Controls.Add(grpInput);
            foreach (TsgcWinFormsCustomInputGauge oGauge in InputGauges())
                oGauge.OnChange = DoInputChange;
        }

        private TsgcWinFormsToggleSwitchGauge gSwitch;
```
