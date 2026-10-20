# TsgcWinFormsKanban - Example

From the shipped demo `Planner\ProjectPlanner\Program.cs`, trimmed to the parts that touch
`TsgcWinFormsKanban`. Open the demo for the whole program.

```csharp
using System;
using System.Drawing;
using System.IO;
using System.Runtime.InteropServices;
using System.Threading.Tasks;
using System.Windows.Forms;
using esegece.sgcPlanner;
using esegece.sgcUICore;
using PlannerDemo;

        private readonly TsgcWinFormsKanban FKanban;
        public TFRMProjectPlanner(string aTestFile, string aSnapshotFile)
        {
            FTestFile = aTestFile;
            FSnapshotFile = aSnapshotFile;
            Text = "sgcPlanner ProjectPlanner (Windows Forms)";
            AutoScaleMode = AutoScaleMode.Dpi;
            AutoScaleDimensions = new SizeF(96F, 96F);
            ClientSize = new Size(1360, 900);
            Font = new Font("Segoe UI", 9F);
            KeyPreview = true;
            FPlanner = new TProjectPlanner(this, (aTestFile != null) || (aSnapshotFile != null));

            Panel pnlTop = new Panel { Dock = DockStyle.Top, Height = 74 };
            Button btnPrior = new Button { Text = "< Week", Location = new Point(8, 7), Width = 80 };
            Button btnToday = new Button { Text = "Today", Location = new Point(92, 7), Width = 80 };
            Button btnNext = new Button { Text = "Week >", Location = new Point(176, 7), Width = 80 };
            chkDark = new CheckBox { Text = "Dark theme", AutoSize = true, Location = new Point(276, 11) };
            // the second row: the Gantt options and the undo / redo of the data
            btnUndo = new Button { Text = "Undo", Location = new Point(8, 41), Width = 70, Enabled = false };
            btnRedo = new Button { Text = "Redo", Location = new Point(84, 41), Width = 70, Enabled = false };
            chkTiers = new CheckBox { Text = "3-tier timescale", AutoSize = true, Location = new Point(172, 45) };
            chkHistogram = new CheckBox { Text = "Resource histogram", AutoSize = true, Location = new Point(296, 45) };
            cboResource = new ComboBox { DropDownStyle = ComboBoxStyle.DropDownList, Location = new Point(440, 42),
                Width = 150, Enabled = false };
            Label lblHint = new Label { AutoSize = true, Location = new Point(606, 46),
                Text = "F2 renames the selected task in the Gantt grid. Ctrl+Z / Ctrl+Y undo and redo a drag or an edit." };
            pnlTop.Controls.AddRange(new Control[] { btnPrior, btnToday, btnNext, chkDark, btnUndo, btnRedo, chkTiers,
                chkHistogram, cboResource, lblHint });
            FHints = new ToolTip();
            lblStatus = new Label { Dock = DockStyle.Bottom, Height = 24, TextAlign = ContentAlignment.MiddleLeft,
                Text = "  Drag a card on the board and watch the Gantt and the Scheduler follow." };

            FGantt = new TsgcWinFormsGantt { Dock = DockStyle.Top, Height = 380, Data = FPlanner.Data,
                InplaceEdit = true };
            FKanban = new TsgcWinFormsKanban { Dock = DockStyle.Left, Width = 790, Data = FPlanner.Data };
            FScheduler = new TsgcWinFormsScheduler { Dock = DockStyle.Fill, Data = FPlanner.Data };
            Panel pnlBottom = new Panel { Dock = DockStyle.Fill };
            // docking runs from the last control added to the first
            pnlBottom.Controls.Add(FScheduler);
            pnlBottom.Controls.Add(FKanban);
            Controls.Add(pnlBottom);
            Controls.Add(FGantt);
            Controls.Add(pnlTop);
            Controls.Add(lblStatus);
            FPlanner.SetupViews();
            DoFillResources();
            // the undo history starts with the generated project
            FPlanner.Data.Undo.Clear();
            FPlanner.Data.Undo.OnChange = (s) => DoUndoChange();
            DoUndoChange();
            FPlanner.ExtraChecks = DoExtraChecks;

            btnUndo.Click += (s, e) => DoUndo();
            btnRedo.Click += (s, e) => DoRedo();
            // the top tier shows the unit above the major tier (TimeScale.TopFormat)
            chkTiers.CheckedChanged += (s, e) => FGantt.TimeScale.TierCount = chkTiers.Checked ? 3 : 2;
            chkHistogram.CheckedChanged += (s, e) =>
            {
                FGantt.ShowHistogram = chkHistogram.Checked;
                cboResource.Enabled = chkHistogram.Checked;
            };
            cboResource.SelectedIndexChanged += (s, e) => DoResourceChange();
            KeyDown += DoKeyDown;
            btnPrior.Click += (s, e) => FScheduler.Prior();
            btnToday.Click += (s, e) => FScheduler.GoToday();
            btnNext.Click += (s, e) => FScheduler.Next();
            chkDark.CheckedChanged += (s, e) =>
            {
                TsgcUITheme vTheme = chkDark.Checked ? TsgcUITheme.utDark : TsgcUITheme.utLight;
                FGantt.Theme = vTheme;
                FKanban.Theme = vTheme;
                FScheduler.Theme = vTheme;
            };
            FKanban.OnCardMoved = (s, aItem) => lblStatus.Text = "  " + FPlanner.CardMovedText(aItem);
            Shown += (s, e) => BeginInvoke(new Action(DoShown));

            if ((FTestFile != null) || (FSnapshotFile != null))
            {
                StartPosition = FormStartPosition.Manual;
                Location = new Point(-32000, -32000);
                ShowInTaskbar = false;
            }
            else
                StartPosition = FormStartPosition.CenterScreen;
        }
```
