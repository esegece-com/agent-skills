# TsgcAvaloniaSparkline - Example

From the shipped demo `Charts\SparklineAvalonia\Program.cs`, trimmed to the parts that touch
`TsgcAvaloniaSparkline`. Open the demo for the whole program.

```csharp
using System;
using System.Globalization;
using Avalonia;
using Avalonia.Controls;
using Avalonia.Controls.ApplicationLifetimes;
using Avalonia.Controls.Primitives;
using Avalonia.Layout;
using Avalonia.Media;
using Avalonia.Themes.Fluent;
using Avalonia.Threading;
using esegece.sgcCharts;
using esegece.sgcUICore;

            public TsgcAvaloniaSparkline View;
        private static TKPI DoKPI(string aCaption, string aUnits, double aValue, double aStep, double aMin,
            double aMax, TsgcChartSparklineKind aKind)
        {
            TKPI vResult = new TKPI { Units = aUnits, Value = aValue, Step = aStep, Min = aMin, Max = aMax };
            vResult.Title = new TextBlock { Text = aCaption };
            vResult.Current = new TextBlock { FontSize = 22, FontWeight = FontWeight.SemiBold };
            vResult.View = new TsgcAvaloniaSparkline { Kind = aKind };
            DockPanel.SetDock(vResult.Title, Dock.Top);
            DockPanel.SetDock(vResult.Current, Dock.Top);
            DockPanel oPanel = new DockPanel();
            oPanel.Children.Add(vResult.Title);
            oPanel.Children.Add(vResult.Current);
            oPanel.Children.Add(vResult.View);
            vResult.Card = new Border
            {
                Child = oPanel, BorderThickness = new Thickness(1), CornerRadius = new CornerRadius(6),
                Margin = new Thickness(6), Padding = new Thickness(12, 10, 12, 12)
            };
            return vResult;
        }
```
