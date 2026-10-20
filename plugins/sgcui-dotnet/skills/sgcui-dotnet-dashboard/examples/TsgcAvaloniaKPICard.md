# TsgcAvaloniaKPICard - Example

From the shipped demo `Dashboard\BasicAvalonia\Program.cs`, trimmed to the parts that touch
`TsgcAvaloniaKPICard`. Open the demo for the whole program.

```csharp
using System;
using System.Collections.Generic;
using System.IO;
using System.Threading.Tasks;
using Avalonia;
using Avalonia.Controls;
using Avalonia.Controls.ApplicationLifetimes;
using Avalonia.Layout;
using Avalonia.Media;
using Avalonia.Themes.Fluent;
using Avalonia.Threading;
using esegece.sgcDashboard;
using esegece.sgcGrid;
using esegece.sgcUICore;

        private readonly TsgcAvaloniaKPICard kpiRevenue;
        private readonly TsgcAvaloniaKPICard kpiUsers;
        private readonly TsgcAvaloniaKPICard kpiCPU;
        private readonly TsgcAvaloniaKPICard kpiOrders;
        private TsgcAvaloniaKPICard DoAddKPI(string aTileTitle, int aCol, string aTitle, string aIcon, string aFooter,
            uint aAccent)
        {
            TsgcAvaloniaKPICard oCard = new TsgcAvaloniaKPICard { Title = aTitle, Icon = aIcon, FooterText = aFooter,
                AccentColor = aAccent };
            DoAddTile(aTileTitle, aCol, 0, 3, 2, oCard);
            return oCard;
        }

        private void DoFeed(TsgcAvaloniaKPICard aCard, ref double aValue, double aStep, double aMin, double aMax,
            string aFormat)
        {
            double vOld = aValue;
            aValue = Math.Max(aMin, Math.Min(aMax, aValue + (FRandom.NextDouble() - 0.5) * 2 * aStep));
            aCard.AddValue(aValue);
            aCard.Value = aValue.ToString(aFormat);
            double vDelta = aValue - vOld;
            aCard.Trend = vDelta > 0 ? TsgcDashboardKPITrend.ktUp :
                (vDelta < 0 ? TsgcDashboardKPITrend.ktDown : TsgcDashboardKPITrend.ktNeutral);
            aCard.TrendValue = vOld != 0 ? (vDelta / vOld * 100).ToString("+0.0;-0.0;0.0") + "%" : "";
        }
```
