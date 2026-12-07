# TsgcWpfSparkline - Example

From the shipped demo `Charts\SparklineWpf\MainWindow.xaml.cs`, trimmed to the parts that touch
`TsgcWpfSparkline`. Open the demo for the whole program.

```csharp
using System;
using System.Globalization;
using System.Windows;
using System.Windows.Controls;
using System.Windows.Media;
using System.Windows.Threading;
using esegece.sgcCharts;
using esegece.sgcUICore;

            public TsgcWpfSparkline View;
        private static TKPI DoKPI(TsgcWpfSparkline aView, TextBlock aCurrent, string aUnits, double aValue,
            double aStep, double aMin, double aMax)
        {
            return new TKPI
            {
                View = aView, Current = aCurrent, Units = aUnits, Value = aValue, Step = aStep, Min = aMin,
                Max = aMax
            };
        }
```
