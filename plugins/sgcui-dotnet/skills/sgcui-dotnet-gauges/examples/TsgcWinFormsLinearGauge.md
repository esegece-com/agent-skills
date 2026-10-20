# TsgcWinFormsLinearGauge - Example

From the shipped demo `Suite\Markets\Modules\MktModRisk.cs`, trimmed to the parts that touch
`TsgcWinFormsLinearGauge`. Open the demo for the whole program.

```csharp
using System;
using System.Drawing;
using System.Windows.Forms;
using esegece.sgcDashboard;
using esegece.sgcGauges;
using esegece.sgcGrid;
using esegece.sgcUICore;
using sgcUIDemo;

        private readonly TsgcWinFormsLinearGauge[] FGross = new TsgcWinFormsLinearGauge[Mkt.MKT_SECTORS];
        private readonly TsgcWinFormsLinearGauge[] FNet = new TsgcWinFormsLinearGauge[Mkt.MKT_SECTORS];
        private void DoBuildExposure()
        {
            for (int s = 0; s < Mkt.MKT_SECTORS; s++)
            {
                double vLimit = Mkt.Data.SectorLimit(s) / 1000000;
                // gross: bullet against the sector limit
                FGross[s] = new TsgcWinFormsLinearGauge();
                FGross[s].Orientation = TsgcGaugeOrientation.gloHorizontal;
                FGross[s].LinearStyle = TsgcGaugeLinearStyle.glsBullet;
                FGross[s].Units = "M";
                FGross[s].ValueFormat = "0.0";
                FTileGross.Controls.Add(FGross[s]);
                FGrossLbl[s] = DoCreateLabel(FTileGross);
                FGross[s].Target = vLimit;
                FGross[s].Animation.Enabled = false;
                TsgcGaugeScale oScale = FGross[s].Scales[0];
                oScale.Minimum = 0;
                oScale.Maximum = vLimit * 1.25;
                oScale.MajorInterval = vLimit * 1.25;
                oScale.MinorCount = 0;
                oScale.ShowLabels = false;
                DoAddRange(oScale, 0, vLimit * 0.75, 0);
                DoAddRange(oScale, vLimit * 0.75, vLimit, 0);
                DoAddRange(oScale, vLimit, vLimit * 1.25, 0);
                // net: a bar from zero, long to the right, short to the left
                FNet[s] = new TsgcWinFormsLinearGauge();
                FNet[s].Orientation = TsgcGaugeOrientation.gloHorizontal;
                FNet[s].LinearStyle = TsgcGaugeLinearStyle.glsBar;
                FNet[s].Units = "M";
                FNet[s].ValueFormat = "+0.0;-0.0;0.0";
                FTileNet.Controls.Add(FNet[s]);
                FNetLbl[s] = DoCreateLabel(FTileNet);
                FNet[s].Animation.Enabled = false;
                oScale = FNet[s].Scales[0];
                oScale.Minimum = -vLimit / 2;
                oScale.Maximum = vLimit / 2;
                oScale.MajorInterval = vLimit / 2;
                oScale.MinorCount = 0;
                oScale.ShowLabels = false;
                if (FNet[s].Pointers.Count == 0)
                    FNet[s].Pointers.Add();
                FNet[s].Pointers[0].Kind = TsgcGaugePointerKind.gpkBar;
                FNet[s].Pointers[0].Origin = 0;
            }
            FTileGross.Resize += (s, e) => DoLayoutStack(FTileGross);
            FTileNet.Resize += (s, e) => DoLayoutStack(FTileNet);
        }
```
