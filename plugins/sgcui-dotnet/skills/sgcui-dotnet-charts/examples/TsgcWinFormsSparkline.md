# TsgcWinFormsSparkline - Example

From the shipped demo `Charts\Sparkline\Program.cs`, trimmed to the parts that touch
`TsgcWinFormsSparkline`. Open the demo for the whole program.

```csharp
using System;
using System.Drawing;
using System.Globalization;
using System.Windows.Forms;
using esegece.sgcCharts;
using esegece.sgcUICore;

            public TsgcWinFormsSparkline View;
        private TKPI DoKPI(string aCaption, string aUnits, double aValue, double aStep, double aLow, double aHigh,
            TsgcChartSparklineKind aKind)
        {
            TKPI vResult = new TKPI();
            vResult.Caption = aCaption;
            vResult.Units = aUnits;
            vResult.Value = aValue;
            vResult.Step = aStep;
            vResult.Low = aLow;
            vResult.High = aHigh;
            vResult.Card = new Panel { Dock = DockStyle.Fill, Margin = new Padding(6), Padding = new Padding(12, 10, 12, 12) };
            vResult.Title = new Label { Text = aCaption, Dock = DockStyle.Top, Height = 20 };
            vResult.Current = new Label { Dock = DockStyle.Top, Height = 34, Font = new Font("Segoe UI Semibold", 16f) };
            vResult.View = new TsgcWinFormsSparkline { Dock = DockStyle.Fill, Kind = aKind };
            vResult.Card.Controls.Add(vResult.View);
            vResult.Card.Controls.Add(vResult.Current);
            vResult.Card.Controls.Add(vResult.Title);
            return vResult;
        }
```
