# TsgcWinFormsStatusBar - Example

From the shipped demo `Toolbar\LiveStatus\Program.cs`, trimmed to the parts that touch
`TsgcWinFormsStatusBar`. Open the demo for the whole program.

```csharp
using System;
using System.Collections.Generic;
using System.Diagnostics;
using System.Drawing;
using System.IO;
using System.Runtime.InteropServices;
using System.Threading;
using System.Threading.Tasks;
using System.Windows.Forms;
using esegece.sgcUICore;
using esegece.sgcToolbar;

        private readonly TsgcWinFormsStatusBar FStatusBar;
        public TDownloadWorker(TsgcWinFormsStatusBar aStatusBar, int aSteps, int aDelay, int aSlowStep)
        {
            FStatusBar = aStatusBar;
            FSteps = aSteps;
            FDelay = aDelay;
            FSlowStep = aSlowStep;
            FContext = SynchronizationContext.Current;
            FThread = new Thread(Execute);
            FThread.IsBackground = true;
            FThread.Start();
        }

        private readonly TsgcWinFormsStatusBar StatusBar;
        public TFRMLiveStatus(string aTestFile)
        {
            FTestFile = aTestFile;
            FMainThreadId = Thread.CurrentThread.ManagedThreadId;
            Text = "sgcToolbar - LiveStatus: status bar updated from a worker thread";
            ClientSize = new Size(744, 321);
            StartPosition = FormStartPosition.CenterScreen;

            Toolbar = new TsgcWinFormsToolbar();
            Toolbar.Dock = DockStyle.Top;
            Toolbar.Model.BeginUpdate();
            try
            {
                AddItem(TsgcToolbarItemKind.tikButton, "Start", ">", "Start the simulated download");
                AddItem(TsgcToolbarItemKind.tikButton, "Stop", "X", "Stop the download");
                AddItem(TsgcToolbarItemKind.tikSeparator, "", "", "");
                AddItem(TsgcToolbarItemKind.tikLabel, "Simulated download, updated from a worker thread", "", "");
                AddItem(TsgcToolbarItemKind.tikSpacer, "", "", "");
                AddItem(TsgcToolbarItemKind.tikToggle, "Dark", "D", "Switch between the light and the dark theme");
                AddItem(TsgcToolbarItemKind.tikButton, "Finished", "F",
                    "Downloads ended since the last click, a click clears the count");
            }
            finally
            {
                Toolbar.Model.EndUpdate();
            }
            Toolbar.OnItemClick = ToolbarItemClick;

            StatusBar = new TsgcWinFormsStatusBar();
            StatusBar.Dock = DockStyle.Bottom;
            TsgcStatusBarPanel oPanel = StatusBar.Panels.Add();
            oPanel.Text = "Press Start to begin";
            oPanel.Spring = true;
            oPanel = StatusBar.Panels.Add();
            oPanel.Kind = TsgcStatusPanelKind.spkProgress;
            oPanel.Width = 160;
            oPanel = StatusBar.Panels.Add();
            oPanel.Kind = TsgcStatusPanelKind.spkIndicator;
            oPanel.Text = "Idle";
            oPanel.Width = 100;
            oPanel = StatusBar.Panels.Add();
            oPanel.Text = "Chunk 0 / 50";
            oPanel.AutoSize = true;

            memInfo = new TextBox();
            memInfo.Multiline = true;
            memInfo.ReadOnly = true;
            memInfo.ScrollBars = ScrollBars.Vertical;
            memInfo.Dock = DockStyle.Fill;
            memInfo.Text = string.Join(Environment.NewLine, new string[] {
                "Start runs a worker thread that simulates a download of 50 chunks.",
                "",
                "The thread calls SetProgress, SetIndicator and SetPanelText of the status",
                "bar directly, without Invoke: the status bar guards the values and",
                "repaints in the main thread.",
                "",
                "The indicator is green while the download runs, yellow while a chunk is",
                "slow and red when the download is stopped.",
                "" });

            Controls.Add(memInfo);
            Controls.Add(StatusBar);
            Controls.Add(Toolbar);
            DoUpdateButtons();

            FormClosing += (s, e) => DoFormClosing();
            if (FTestFile != null)
            {
                StartPosition = FormStartPosition.Manual;
                Location = new Point(-32000, -32000);
                ShowInTaskbar = false;
                Shown += (s, e) => BeginInvoke(new MethodInvoker(DoRunTest));
            }
        }
```
