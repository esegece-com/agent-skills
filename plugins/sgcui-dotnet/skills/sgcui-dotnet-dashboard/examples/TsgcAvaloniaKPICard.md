# TsgcAvaloniaKPICard - Example

From the shipped demo `Navigation\SidebarAppAvalonia\Program.cs`, trimmed to the parts that touch
`TsgcAvaloniaKPICard`. Open the demo for the whole program.

```csharp
using System;
using System.Collections.Generic;
using System.IO;
using Avalonia;
using Avalonia.Controls;
using Avalonia.Controls.ApplicationLifetimes;
using Avalonia.Input;
using Avalonia.Layout;
using Avalonia.Media;
using Avalonia.Themes.Fluent;
using Avalonia.Threading;
using esegece.sgcDashboard;
using esegece.sgcNavigation;
using esegece.sgcUICore;

        private readonly TsgcAvaloniaKPICard kpiOrders;
        private readonly TsgcAvaloniaKPICard kpiRevenue;
        private TsgcAvaloniaKPICard DoAddKPI(string aTileTitle, string aCardTitle, int aCol)
        {
            TsgcAvaloniaKPICard oCard = new TsgcAvaloniaKPICard { Title = aCardTitle };
            TsgcAvaloniaDashboardTile oTile = new TsgcAvaloniaDashboardTile
            {
                Title = aTileTitle,
                Col = aCol,
                Row = 0,
                ColSpan = 6,
                RowSpan = 2,
                Content = oCard
            };
            Dashboard.Tiles.Add(oTile);
            return oCard;
        }

        private void DoFeedKPI(TsgcAvaloniaKPICard aCard, ref double aValue, double aStep, double aMin, double aMax,
            string aFormat)
        {
            double vOld = aValue;
            aValue = Math.Min(aMax, Math.Max(aMin, aValue + (FRandom.NextDouble() - 0.5) * 2 * aStep));
            aCard.AddValue(aValue);
            aCard.Value = aValue.ToString(aFormat);
            if (aValue > vOld)
                aCard.Trend = TsgcDashboardKPITrend.ktUp;
            else if (aValue < vOld)
                aCard.Trend = TsgcDashboardKPITrend.ktDown;
            else
                aCard.Trend = TsgcDashboardKPITrend.ktNeutral;
            aCard.TrendValue = ((aValue - vOld) / vOld * 100).ToString("+0.0;-0.0;0.0") + "%";
        }
```
