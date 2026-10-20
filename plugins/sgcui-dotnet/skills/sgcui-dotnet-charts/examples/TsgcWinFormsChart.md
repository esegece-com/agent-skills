# TsgcWinFormsChart - Example

From the shipped demo `Charts\BusinessCharts\Program.cs`, trimmed to the parts that touch
`TsgcWinFormsChart`. Open the demo for the whole program.

```csharp
using System;
using System.Diagnostics;
using System.Drawing;
using System.Globalization;
using System.Windows.Forms;
using esegece.sgcCharts;

        private readonly TsgcWinFormsChart[] FViews;
        public TFRMBusinessCharts(double aAutoClose)
        {
            FAutoClose = aAutoClose;
            Text = "sgcCharts .NET: BusinessCharts (WinForms)";
            ClientSize = new Size(1100, 700);
            StartPosition = FormStartPosition.CenterScreen;

            FTabs = new TabControl();
            FTabs.Dock = DockStyle.Fill;
            FViews = new TsgcWinFormsChart[FCharts.Charts.Length];
            for (int i = 0; i < FViews.Length; i++)
            {
                TabPage oPage = new TabPage(TBusinessCharts.CS_PAGE_NAMES[i]);
                FViews[i] = new TsgcWinFormsChart();
                FViews[i].Dock = DockStyle.Fill;
                FViews[i].Chart = FCharts.Charts[i];
                oPage.Controls.Add(FViews[i]);
                FTabs.TabPages.Add(oPage);
            }

            FlowLayoutPanel oBar = new FlowLayoutPanel();
            oBar.Dock = DockStyle.Top;
            oBar.Height = 34;
            oBar.Padding = new Padding(6, 4, 6, 0);
            Label oLabel = new Label();
            oLabel.Text = "Theme";
            oLabel.AutoSize = true;
            oLabel.Padding = new Padding(0, 6, 0, 0);
            ComboBox oTheme = new ComboBox();
            oTheme.DropDownStyle = ComboBoxStyle.DropDownList;
            oTheme.Items.AddRange(TBusinessCharts.CS_THEMES);
            oTheme.SelectedIndex = 0;
            oTheme.SelectedIndexChanged += (s, e) => FCharts.ApplyTheme(oTheme.SelectedIndex);
            Button oAdd = new Button();
            oAdd.Text = "Add row";
            oAdd.AutoSize = true;
            oAdd.Click += (s, e) => FCharts.AddRow();
            Button oEdit = new Button();
            oEdit.Text = "Edit chart...";
            oEdit.AutoSize = true;
            oEdit.Click += (s, e) => FViews[FTabs.SelectedIndex].ShowEditor();
            oBar.Controls.AddRange(new Control[] { oLabel, oTheme, oAdd, oEdit });

            Controls.Add(FTabs);
            Controls.Add(oBar);

            FTimer = new System.Windows.Forms.Timer();
            FTimer.Interval = 100;
            FTimer.Tick += OnTimer;
        }

        private void OnTimer(object Sender, EventArgs e)
        {
            double vNow = FClock.Elapsed.TotalSeconds;
            int vPage = FTabs.SelectedIndex;
            if ((FViews[vPage].FrameCount > 0) && (vNow >= FNextPage))
            {
                FNextPage = vNow + Math.Min(1, FAutoClose / (FViews.Length + 2));
                FCharts.AddRow();
                FTabs.SelectedIndex = (vPage + 1) % FViews.Length;
            }
            if (vNow >= FAutoClose)
            {
                FTimer.Stop();
                int vPainted = 0;
                foreach (TsgcWinFormsChart oView in FViews)
                    if (oView.FrameCount > 0)
                        vPainted++;
                string vReport;
                ExitCode = FCharts.SelfTest("BusinessCharts", vNow, vPainted, out vReport) ? 0 : 1;
                Console.WriteLine(vReport);
                Close();
            }
        }

        protected override void Dispose(bool disposing)
        {
            if (disposing)
            {
                FTimer.Dispose();
                foreach (TsgcWinFormsChart oView in FViews)
                    oView.Chart = null;
                FCharts.Dispose();
            }
            base.Dispose(disposing);
        }
```
