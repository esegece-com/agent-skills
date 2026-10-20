# TsgcAvaloniaStatusBar - Example

From the shipped demo `Toolbar\LiveStatusAvalonia\Program.cs`, trimmed to the parts that touch
`TsgcAvaloniaStatusBar`. Open the demo for the whole program.

```csharp
using System;
using System.Collections.Generic;
using System.Diagnostics;
using System.IO;
using System.Threading;
using System.Threading.Tasks;
using Avalonia;
using Avalonia.Controls;
using Avalonia.Controls.ApplicationLifetimes;
using Avalonia.Media;
using Avalonia.Themes.Fluent;
using Avalonia.Threading;
using esegece.sgcUICore;
using esegece.sgcToolbar;

        private readonly TsgcAvaloniaStatusBar FStatusBar;
        public TDownloadWorker(TsgcAvaloniaStatusBar aStatusBar, int aSteps, int aDelay, int aSlowStep)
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

        private readonly TsgcAvaloniaStatusBar StatusBar;
        public TFRMLiveStatus(string aTestFile)
        {
            FTestFile = aTestFile;
            FMainThreadId = Thread.CurrentThread.ManagedThreadId;
            Title = "sgcToolbar Avalonia - LiveStatus: status bar updated from a worker thread";
            Width = 760;
            Height = 360;

            Toolbar = new TsgcAvaloniaToolbar();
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

            StatusBar = new TsgcAvaloniaStatusBar();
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

            memInfo = new TextBox { IsReadOnly = true, AcceptsReturn = true, TextWrapping = TextWrapping.Wrap };
            memInfo.Text = string.Join(Environment.NewLine, new string[] {
                "Start runs a worker thread that simulates a download of 50 chunks.",
                "",
                "The thread calls SetProgress, SetIndicator and SetPanelText of the status",
                "bar directly, without Dispatcher.UIThread.Invoke: the status bar guards the values and",
                "repaints in the main thread.",
                "",
                "The indicator is green while the download runs, yellow while a chunk is",
                "slow and red when the download is stopped.",
                "" });

            DockPanel oRoot = new DockPanel();
            DockPanel.SetDock(Toolbar, Dock.Top);
            DockPanel.SetDock(StatusBar, Dock.Bottom);
            oRoot.Children.Add(Toolbar);
            oRoot.Children.Add(StatusBar);
            oRoot.Children.Add(memInfo);
            Content = oRoot;
            DoUpdateButtons();

            Closing += (s, e) => DoFormClosing();
            if (FTestFile != null)
            {
                WindowStartupLocation = WindowStartupLocation.Manual;
                Position = new PixelPoint(-32000, -32000);
                ShowInTaskbar = false;
                ShowActivated = false;
                Opened += (s, e) => Dispatcher.UIThread.Post(DoRunTest, DispatcherPriority.Background);
            }
            else
                WindowStartupLocation = WindowStartupLocation.CenterScreen;
        }
```
