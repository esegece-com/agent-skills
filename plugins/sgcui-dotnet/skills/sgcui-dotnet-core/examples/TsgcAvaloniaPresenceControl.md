# TsgcAvaloniaPresenceControl - Example

From the shipped demo `Suite\Realtime\Avalonia\TRealtimeWindow.axaml.cs`, trimmed to the parts that touch
`TsgcAvaloniaPresenceControl`. Open the demo for the whole program.

```csharp
using System;
using Avalonia;
using Avalonia.Controls;
using Avalonia.Controls.ApplicationLifetimes;
using Avalonia.Input.Platform;
using Avalonia.Interactivity;
using Avalonia.Media.Imaging;
using Avalonia.Threading;
using esegece.sgcDashboard;
using esegece.sgcGrid;
using esegece.sgcNavigation;
using esegece.sgcToolbar;
using esegece.sgcUICore;

        public TRealtimeWindow(string aTestFile, string aSnapshotFile)
        {
            InitializeComponent();
            FTestFile = aTestFile;
            FSnapshotFile = aSnapshotFile;
            tmrSim.Tick += tmrSim_Tick;
            tmrTest.Tick += tmrTest_Tick;
            // the self test counts an exception of a paint or a message, never a dialog
            if (FTestFile != null)
                Dispatcher.UIThread.UnhandledException += Dispatcher_UnhandledException;
            // SAME on every host: the models, their seed and the simulator
            FModel = new TRealtimeModel();
            // the toolbar items: the shared seed
            TRealtimeModel.LoadToolbar(tbMain.Items);
            tbMain.OnItemClick = tbMain_ItemClick;
            // the presence controls move from the model of the XAML to the shared one
            TsgcUIPresenceModel oPresence = FModel.Presence;
            avMe.Model = oPresence;
            avTeam.Model = oPresence;
            avTeam.OnUserClick = avTeam_UserClick;
            foreach (Control oRow in pnlRoster.Children)
                if (oRow is Panel)
                    foreach (Control oControl in ((Panel)oRow).Children)
                        if (oControl is TsgcAvaloniaPresenceControl)
                            ((TsgcAvaloniaPresenceControl)oControl).Model = oPresence;
            inbNotifications.Model = FModel.Notifications;
            prfEditor.Preferences = FModel.Preferences;
            tstToasts.Owner = this;
            tstToasts.Model = FModel.Notifications;
            tstToasts.Preferences = FModel.Preferences;
            bdgBell.ItemIndex = TRealtimeModel.CS_RT_BELL;
            bdgBell.Target = tbMain;
            bdgBell.Source = FModel.Notifications;
            actFeed.Model = FModel.Activity;
            actAudit.Model = FModel.Activity;
            logLink.Grid = grdLog;
            logLink.Model = FModel.Log;
            logLink.Active = true;
            TRealtimeModel.ApplyTheme(0);
            DoShowStatus();
        }
```
