---
name: sgcui-dotnet-gauges
description: Use for the eSeGeCe sgcGauges controls in C# or .NET (WinForms, WPF, Avalonia): radial, linear, digital, LED, LED bar, progress ring, VU meter, clock, compass and annunciator gauges, and live feed sources over WebSocket, MQTT and SSE.
compatibility: Requires .NET 8 to 10 or .NET Framework 4.7.2 on Windows for the WinForms and WPF controls, .NET 8 to 10 with Avalonia 12 for the Avalonia controls; the models also target .NET Standard 2.0 and .NET 6. A valid eSeGeCe license is required.
metadata:
  author: eSeGeCe
  version: "2026.11.0"
  product: sgcUI .NET
---

# sgcGauges .NET

sgcGauges draws industrial and dashboard gauges for .NET: radial dials,
linear and bullet bars, seven segment displays, LEDs and LED bars, progress
rings and, in the Registered edition, VU meters, clocks, compasses and
annunciator panels. Each gauge renders in two layers: the face (scales, ticks,
labels, ranges) is cached and only the pointers and the value text are drawn
again when the value changes, so hundreds of gauges can follow a live feed.
The model (`TsgcRadialGauge`, `TsgcLinearGauge`, ...) is framework neutral;
the WinForms, WPF and Avalonia hosts expose its members.

## When to use this skill

- Show a speed, temperature, pressure or level on a dial or a bar
- Colour bands (ranges) on a scale and an alarm threshold with hysteresis
- Light an LED or an annunciator tile when a value crosses a limit
- Update gauges from a worker thread, a PLC poll or an MQTT feed
- Bind a gauge `Value` to a view model property
- Export a gauge to PNG, SVG or PDF, or print it

For charts of a value over time, load `sgcui-dotnet-charts`. For dashboards
made of gauge tiles, load `sgcui-dotnet-dashboard`.

## Install

| Package | What it gives you |
| --- | --- |
| `esegece.sgcGauges` | the gauge models, scales, pointers, ranges, thresholds, animation |
| `esegece.sgcGauges.WinForms` | `TsgcWinForms<Kind>Gauge` controls |
| `esegece.sgcGauges.Wpf` | `TsgcWpf<Kind>Gauge` controls |
| `esegece.sgcGauges.Avalonia` | `TsgcAvalonia<Kind>Gauge` controls |
| `esegece.sgcGauges.sgcWebSockets` | `TsgcGaugeFeedSource_MQTT`, `_WebSocket`, `_SSE` (Registered only) |

Community packages add `.Community` to the id, for example
`esegece.sgcGauges.Avalonia.Community`. The namespace is `esegece.sgcGauges`
on every host, and XAML uses the sgcUI namespace:

```
xmlns:sgc="https://www.esegece.com/sgcui"
```

## Before you start, ask the developer

If your host offers a structured question tool, for example Claude Code's
`AskUserQuestion`, use it. Otherwise ask in chat before writing code:

1. **WinForms, WPF or Avalonia?** The model members are the same on the
   three hosts.
2. **Which edition?** Community has the radial, linear, digital, LED, LED bar
   and progress ring gauges with one scale and one pointer each. The
   Registered edition adds more scales and pointers per gauge, the 14 segment
   and dot matrix displays, and the VU meter, clock, compass and annunciator
   gauges.
3. **Where do the values come from?** A view model (binding), a worker thread
   or a timer, or an sgcWebSockets client.
4. **What happens at a limit?** A colour band only, or an event
   (`OnThreshold`) that also drives an LED or an alarm tile.

## Components in this skill

Replace `<Host>` with `WinForms`, `Wpf` or `Avalonia`:

| Control | Model | Use it for |
| --- | --- | --- |
| `Tsgc<Host>RadialGauge` | `TsgcRadialGauge` | Dials, arcs, semicircles |
| `Tsgc<Host>LinearGauge` | `TsgcLinearGauge` | Thermometers, tanks, bullet bars (`Target`) |
| `Tsgc<Host>DigitalGauge` | `TsgcDigitalGauge` | Seven segment readouts |
| `Tsgc<Host>LEDGauge` | `TsgcLEDGauge` | Status lamps (`Active`, `Blink`, `OnColor`) |
| `Tsgc<Host>LEDBarGauge` | `TsgcLEDBarGauge` | Segmented level bars |
| `Tsgc<Host>ProgressRingGauge` | `TsgcProgressRingGauge` | Percent rings |
| `Tsgc<Host>VUMeterGauge` | `TsgcVUMeterGauge` | Audio level meters (Registered) |
| `Tsgc<Host>ClockGauge` | `TsgcClockGauge` | Analog clocks, `Live` follows the wall time (Registered) |
| `Tsgc<Host>CompassGauge` | `TsgcCompassGauge` | Headings, `Heading` instead of `Value` (Registered) |
| `Tsgc<Host>AnnunciatorGauge` | `TsgcAnnunciatorGauge` | Alarm tile panels, `Tiles[i].State` (Registered) |

Every control has `Gauge` (the model), `Theme`, `OnThreshold`,
`CreatePrintSource`, `ShowPrintPreview` and `ExportToPDF`. The pointer
gauges expose `Scales`, `Pointers`, `Thresholds`, `Animation`, `Title`,
`Units`, `ValueFormat` and `Value`.

## Quickstart, WinForms

```csharp
using System.Drawing;
using System.Windows.Forms;
using esegece.sgcGauges;

namespace GaugesSample
{
    public class TSpeedForm : Form
    {
        private const uint CS_RED = 0xFFE53935;
        private readonly TsgcWinFormsRadialGauge FSpeed;
        private readonly TsgcWinFormsLEDGauge FAlarm;

        public TSpeedForm()
        {
            ClientSize = new Size(480, 300);
            FSpeed = new TsgcWinFormsRadialGauge();
            FSpeed.SetBounds(16, 16, 260, 260);
            FSpeed.Title = "Speed";
            FSpeed.Units = "km/h";
            FSpeed.ValueFormat = "0";
            // a gauge starts with one scale and one pointer
            TsgcGaugeScale oScale = FSpeed.Scales[0];
            oScale.Maximum = 240;
            oScale.MajorInterval = 40;
            TsgcGaugeRange oRange = oScale.Ranges.Add();
            oRange.StartValue = 200;
            oRange.EndValue = 240;
            oRange.Color = CS_RED;
            // OnThreshold fires once per crossing, on the UI thread
            TsgcGaugeThreshold oThreshold = FSpeed.Thresholds.Add();
            oThreshold.Value = 200;
            oThreshold.Direction = TsgcGaugeThresholdDirection.gtdBoth;
            oThreshold.Hysteresis = 10; // back below 190 to clear
            FSpeed.OnThreshold = SpeedThreshold;
            FSpeed.Value = 88;

            FAlarm = new TsgcWinFormsLEDGauge();
            FAlarm.SetBounds(300, 120, 48, 48);
            FAlarm.OnColor = CS_RED;

            Controls.Add(FSpeed);
            Controls.Add(FAlarm);
        }

        private void SpeedThreshold(object Sender, TsgcGaugeThreshold aThreshold, double aValue, bool aRising)
        {
            FAlarm.Active = aRising;
            FAlarm.Blink = aRising;
        }
    }
}
```

Colours are ARGB `uint` values (`0xFFE53935` is opaque red). Set
`Animation.Enabled` and `Animation.Duration` (ms) to let the pointer move to a
new value instead of jumping.

## Quickstart, WPF with a view model

`Value` is a dependency property, one way by default: bind it to the view
model and the gauge follows. Scales and ranges are set in code.

```xml
<Window x:Class="GaugesSample.TBoilerWindow"
        xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
        xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
        xmlns:sgc="https://www.esegece.com/sgcui"
        Title="Boiler" Width="560" Height="320">
    <StackPanel Orientation="Horizontal" Margin="16">
        <sgc:TsgcWpfRadialGauge x:Name="Pressure" Width="240" Height="240"
                                Title="Pressure" Units="bar" ValueFormat="0.0"
                                Value="{Binding Pressure}" />
        <sgc:TsgcWpfLinearGauge x:Name="Level" Width="90" Height="240" Margin="16,0"
                                Title="Level" Units="%" Value="{Binding Level}" />
        <sgc:TsgcWpfProgressRingGauge Width="120" Height="120" Value="{Binding Level}" />
    </StackPanel>
</Window>
```

```csharp
using System;
using System.ComponentModel;
using System.Threading;
using System.Threading.Tasks;
using System.Windows;

namespace GaugesSample
{
    public class TBoilerViewModel : INotifyPropertyChanged
    {
        private double FPressure;
        private double FLevel;

        public event PropertyChangedEventHandler PropertyChanged;

        public double Pressure
        {
            get { return FPressure; }
            set { FPressure = value; DoChanged(nameof(Pressure)); }
        }

        public double Level
        {
            get { return FLevel; }
            set { FLevel = value; DoChanged(nameof(Level)); }
        }

        private void DoChanged(string aName)
        {
            PropertyChanged?.Invoke(this, new PropertyChangedEventArgs(aName));
        }
    }

    public partial class TBoilerWindow : Window
    {
        private readonly TBoilerViewModel FModel = new TBoilerViewModel();

        public TBoilerWindow()
        {
            InitializeComponent();
            Pressure.Scales[0].Maximum = 16;
            Pressure.Scales[0].MajorInterval = 2;
            Pressure.Animation.Enabled = true;
            DataContext = FModel;
            // WPF marshals PropertyChanged of a scalar property to the UI thread
            Task.Run(() =>
            {
                Random oRandom = new Random();
                for (int i = 0; i < 600; i++)
                {
                    FModel.Pressure = 8 + oRandom.NextDouble() * 4;
                    FModel.Level = 40 + oRandom.Next(30);
                    Thread.Sleep(500);
                }
            });
        }
    }
}
```

## Quickstart, Avalonia

On Avalonia `Value` is the styled property
`TsgcAvaloniaCustomGauge.ValueProperty`, two way by default, and
`Value="{Binding ...}"` compiles on every gauge type. Avalonia 12 compiles
bindings, so the view declares `x:DataType`. Raise `PropertyChanged`
on the UI thread (`Dispatcher.UIThread.Post`) or write the model directly
from the worker thread, as in the next section.

```xml
<Window xmlns="https://github.com/avaloniaui"
        xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
        xmlns:sgc="https://www.esegece.com/sgcui"
        xmlns:vm="using:GaugesSample"
        x:Class="GaugesSample.TTankWindow"
        x:DataType="vm:TTankViewModel"
        Title="Tank" Width="420" Height="320">
    <StackPanel Orientation="Horizontal" Margin="16">
        <sgc:TsgcAvaloniaRadialGauge x:Name="FlowGauge" Width="240" Height="240"
                                     Title="Flow" Units="l/min"
                                     Value="{Binding Flow}" />
        <sgc:TsgcAvaloniaLEDGauge Width="48" Height="48" Active="{Binding Pumping}" />
    </StackPanel>
</Window>
```

```csharp
using System.ComponentModel;
using Avalonia.Controls;

namespace GaugesSample
{
    public class TTankViewModel : INotifyPropertyChanged
    {
        private double FFlow = 35;
        private bool FPumping = true;

        public event PropertyChangedEventHandler PropertyChanged;

        public double Flow
        {
            get { return FFlow; }
            set { FFlow = value; PropertyChanged?.Invoke(this, new PropertyChangedEventArgs(nameof(Flow))); }
        }

        public bool Pumping
        {
            get { return FPumping; }
            set { FPumping = value; PropertyChanged?.Invoke(this, new PropertyChangedEventArgs(nameof(Pumping))); }
        }
    }

    public partial class TTankWindow : Window
    {
        public TTankWindow()
        {
            InitializeComponent();
            DataContext = new TTankViewModel();
        }
    }
}
```

## Live values from a worker thread

The model is thread safe. A worker thread, a socket handler or an MQTT event
can write the value directly; the control repaints only the dynamic layer, at
most at its frame rate, on the UI thread. `SetValue(pointer, value, animate)`
writes one pointer of the model:

```csharp
using System;
using System.Threading;
using Avalonia.Controls;
using esegece.sgcGauges;

namespace GaugesSample
{
    public class TPlcWindow : Window
    {
        private readonly TsgcAvaloniaRadialGauge FRpm;
        private readonly Thread FPoll;
        private volatile bool FStop;

        public TPlcWindow()
        {
            FRpm = new TsgcAvaloniaRadialGauge();
            FRpm.Title = "RPM";
            FRpm.Scales[0].Maximum = 6000;
            FRpm.Scales[0].MajorInterval = 1000;
            FRpm.Animation.Enabled = true;
            FRpm.Animation.Duration = 300;
            Content = FRpm;
            FPoll = new Thread(DoPoll);
            FPoll.IsBackground = true;
            FPoll.Start();
            Closed += (s, e) => FStop = true;
        }

        private void DoPoll()
        {
            Random oRandom = new Random();
            while (!FStop)
            {
                // thread safe: no Dispatcher call; the pointer animates to the value
                FRpm.Gauge.SetValue(0, 2500 + oRandom.Next(1500), true);
                Thread.Sleep(200);
            }
        }
    }
}
```

For an sgcWebSockets feed (Registered), `TsgcGaugeFeedSource_MQTT` takes the
MQTT client in `Client`, and each entry of `Bindings.Add()` maps a `Topic` and
a JSON `ValuePath` to a `Gauge` and `PointerIndex`.

## Writing code for both editions

One project can build the Registered and the Community packages. The
Registered only gauges do not exist in Community, so guard them:

```csharp
using System.Windows.Forms;
using esegece.sgcGauges;

namespace GaugesSample
{
    public class TPanelForm : Form
    {
        public TPanelForm()
        {
            FlowLayoutPanel oPanel = new FlowLayoutPanel();
            oPanel.Dock = DockStyle.Fill;
            Controls.Add(oPanel);
            TsgcWinFormsDigitalGauge oDigital = new TsgcWinFormsDigitalGauge();
            oDigital.SetBounds(0, 0, 200, 80);
            oDigital.Value = 42.5;
            oPanel.Controls.Add(oDigital);
#if !SGC_COMMUNITY
            // Registered edition: the clock, the compass, the VU meter and the annunciator
            TsgcWinFormsClockGauge oClock = new TsgcWinFormsClockGauge();
            oClock.SetBounds(0, 0, 160, 160);
            oClock.Live = true;
            oPanel.Controls.Add(oClock);
#endif
        }
    }
}
```

Define `SGC_COMMUNITY` in the Community build of your own project (the sgcUI
projects do it for `-p:SgcCommunity=true`).

## Things that catch people out

- Community draws only the first scale and the first pointer. Extra entries in
  `Scales` and `Pointers` are kept but not drawn.
- `OnThreshold` fires on the UI thread once per crossing, also when the value
  was written by another thread; `Hysteresis` keeps a noisy value from firing
  on every sample. It is a delegate property: assign it with `=`.
- On WPF, `Value` binds one way by default; add `Mode=TwoWay` when the view
  model must receive values written to the gauge. On Avalonia it binds two way
  by default. Both bind in XAML: `Value="{Binding Flow}"`.
- The compass uses `Heading`, not `Value`; the clock uses `Time` and `Live`.
- A change of a scale, range, title or colour renders the face again; a value
  change does not. Wrap a batch of face changes in `Gauge.BeginUpdate()` and
  `Gauge.EndUpdate()`.
- Animation runs only while `Animation.Enabled` is true and `Duration` is
  above 0; at design time there is none.

## Routing

- **API detail**: `reference/api/<Component>.md` has the properties, events and methods, each with its C# signature and, where the help documents it, a description. A documented component also has an `## Overview` section and a `## Method details` section with each method's parameters, return value, remarks and C# example.
- **Option / enum / delegate types**: property and event types link to `reference/types/<TypeName>.md`.
- **Examples**: `examples/<Component>.md` is a trimmed snippet from the shipped demo; `examples/index.md` maps every component to its demo.
- **Getting started**: `concepts/overview.md` covers the packages, the namespaces, the host naming rule and XAML.

## What is documented

Public instance properties, events and methods declared anywhere in the
library's own class chain. Members inherited from the .NET base classes are
left out, as are internals, so a page shows the surface a caller writes
against and nothing else.

If a component you need is not here, read `concepts/coverage.md` in the
`sgcui-dotnet` skill before assuming a different name for it.
The .NET assemblies carry fewer components than the Delphi library, and saying
so is more useful than guessing an API that does not exist.
