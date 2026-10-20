# TsgcWinFormsGantt - Example

From the shipped demo `Suite\Portfolio\Modules\PmoModGantt.cs`, trimmed to the parts that touch
`TsgcWinFormsGantt`. Open the demo for the whole program.

```csharp
using System;
using System.Collections.Generic;
using System.Drawing;
using System.Drawing.Drawing2D;
using System.Globalization;
using System.IO;
using System.Windows.Forms;
using esegece.sgcDashboard;
using esegece.sgcEditors;
using esegece.sgcGauges;
using esegece.sgcPlanner;
using esegece.sgcUICore;
using sgcUIDemo;

        private readonly TsgcWinFormsGantt FGantt;
        private readonly TsgcWinFormsGantt FGanttCrit;
        public PmoModGantt()
        {
            PmoApp.PlannerDates();
            FCritData = new TsgcPlannerData();

            // top strip: what-if card, three KPI cards, finish gauge
            FWhatIfOuter = DoPanel(this);
            FWhatIfOuter.Padding = new Padding(1);
            FWhatIf = DoPanel(FWhatIfOuter);
            FWhatIf.Dock = DockStyle.Fill;
            FSlider = new TsgcWinFormsRangeSlider();
            FSlider.Min = 0;
            FSlider.Max = Pmo.PMO_MAX_DELAY;
            FSlider.Step = 1;
            FSlider.LargeStep = 5;
            FSlider.TickInterval = 5;
            FSlider.ShowLabels = true;
            FSlider.Value = 0;
            FSlider.OnFormatLabel = OnSliderLabel;
            FSlider.OnChange = OnSliderChange;
            FWhatIf.Controls.Add(FSlider);
            new ToolTip().SetToolTip(FSlider, "Drag to delay the turbine delivery of the P01 supplier");
            FWhatIfPaint = new PmoPaintBox();
            FWhatIfPaint.Paint += OnWhatIfPaint;
            FWhatIf.Controls.Add(FWhatIfPaint);
            FWhatIf.Resize += OnWhatIfResize;

            string[] vTitles = { "Projects on time", "Portfolio finish", "Critical path" };
            string[] vIcons = { "#", "F", "!" };
            uint[] vAccents = { 0xFF16A34A, 0xFF4F46E5, 0xFFDC2626 };
            for (int i = 0; i < 3; i++)
            {
                FKPI[i] = new TsgcWinFormsKPICard();
                FKPI[i].Title = vTitles[i];
                FKPI[i].Icon = vIcons[i];
                FKPI[i].AccentColor = vAccents[i];
                FKPI[i].MaxPoints = Pmo.PMO_MAX_DELAY + 1;
                Controls.Add(FKPI[i]);
            }

            FGaugeOuter = DoPanel(this);
            FGaugeOuter.Padding = new Padding(1);
            FGauge = new TsgcWinFormsRadialGauge();
            FGauge.Dock = DockStyle.Fill;
            FGauge.RadialStyle = TsgcGaugeRadialStyle.grsHalf;
            FGauge.BezelStyle = TsgcGaugeBezelStyle.gbzNone;
            FGauge.Title = "";
            FGauge.Units = "days vs target";
            FGauge.ValueFormat = "+0;-0;0";
            FGauge.Animation.Enabled = true;
            FGauge.Animation.Duration = 600;
            FGauge.Animation.Easing = TsgcGaugeEasing.geCubicOut;
            TsgcGaugeScale oScale = FGauge.Scales[0];
            oScale.Minimum = -CS_GAUGE_RANGE;
            oScale.Maximum = CS_GAUGE_RANGE;
            oScale.MajorInterval = 10;
            oScale.MinorCount = 4;
            DoAddRange(oScale, -CS_GAUGE_RANGE, -5, 0xFF16A34A);
            DoAddRange(oScale, -5, 0, 0xFFD97706);
            DoAddRange(oScale, 0, CS_GAUGE_RANGE, 0xFFDC2626);
            // the target as a marker on the scale
            TsgcGaugePointer oPointer = FGauge.Pointers.Add();
            oPointer.Kind = TsgcGaugePointerKind.gpkMarker;
            oPointer.Value = 0;
            oPointer.Color = 0xFFDC2626;
            FGaugeOuter.Controls.Add(FGauge);

            // right: the 12 projects against their target
            FListOuter = DoPanel(this);
            FListOuter.Padding = new Padding(1);
            FListPanel = DoPanel(FListOuter);
            FListPanel.Dock = DockStyle.Fill;
            FList = new PmoPaintBox();
            FList.Dock = DockStyle.Fill;
            FList.Paint += OnListPaint;
            FListPanel.Controls.Add(FList);

            // the Gantt card
            FGanttOuter = DoPanel(this);
            FGanttOuter.Padding = new Padding(1);
            FGanttCard = DoPanel(FGanttOuter);
            FGanttCard.Dock = DockStyle.Fill;

            FGantt = new TsgcWinFormsGantt();
            FGantt.Dock = DockStyle.Fill;
            DoSetupGantt(FGantt);
            FGantt.AutoSchedule = true;
            FGantt.OnItemDblClick = OnGanttDblClick;
            FGantt.Data = Pmo.Data.Planner;
            FGantt.Resize += OnGanttResize;
            FGanttCard.Controls.Add(FGantt);

            FGanttCrit = new TsgcWinFormsGantt();
            FGanttCrit.Dock = DockStyle.Fill;
            DoSetupGantt(FGanttCrit);
            FGanttCrit.AutoSchedule = false;
            FGanttCrit.ReadOnly = true;
            FGanttCrit.Data = FCritData;
            FGanttCrit.Visible = false;
            FGanttCrit.Resize += OnGanttResize;
            FGanttCard.Controls.Add(FGanttCrit);

            FGanttHead = new PmoPaintBox();
            FGanttHead.Dock = DockStyle.Top;
            FGanttHead.Height = CS_HEAD_HEIGHT;
            FGanttHead.Paint += OnHeadPaint;
            FGanttCard.Controls.Add(FGanttHead);

            Resize += OnFrameResize;
        }

        private static void DoSetupGantt(TsgcWinFormsGantt aGantt)
        {
            aGantt.BorderStyle = BorderStyle.None;
            aGantt.Columns.Clear();
            aGantt.Columns.AddColumn(TsgcPlannerGanttField.pgcTitle, 214);
            aGantt.Columns.AddColumn(TsgcPlannerGanttField.pgcFinish, 84);
            aGantt.TreeWidth = 300;
            aGantt.RowHeight = 20;
            aGantt.DurationUnit = TsgcPlannerDurationUnit.pduDays;
            aGantt.BarColorMode = TsgcPlannerBarColorMode.pbcStatus;
            aGantt.ShowProgress = true;
            aGantt.ShowToday = true;
            aGantt.ShowDependencies = true;
            aGantt.ShowCriticalPath = true;
            aGantt.ShowBaseline = true;
            aGantt.TimeScale.Zoom = TsgcPlannerZoom.pzQuarters;
            aGantt.TimeScale.ShowNonWorking = false;
        }

        private static void DoFitTimeScale(TsgcWinFormsGantt aGantt)
        {
            // Apr 2025 .. Mar 2028: 12 quarters across the chart width
            int vChart = aGantt.ClientSize.Width - aGantt.TreeWidth - 20;
            if (vChart < 240)
                vChart = 240;
            aGantt.TimeScale.Zoom = TsgcPlannerZoom.pzQuarters;
            aGantt.TimeScale.TickWidth = Math.Max(40, vChart / 12);
            aGantt.ZoomToFit();
        }

        private void OnGanttResize(object aSender, EventArgs aArgs)
        {
            DoFitTimeScale((TsgcWinFormsGantt)aSender);
        }
```
