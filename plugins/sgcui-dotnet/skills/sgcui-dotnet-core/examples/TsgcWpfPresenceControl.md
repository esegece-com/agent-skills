# TsgcWpfPresenceControl - Example

From the shipped demo `Suite\Realtime\Wpf\TRealtimeWindow.xaml.cs`, trimmed to the parts that touch
`TsgcWpfPresenceControl`. Open the demo for the whole program.

```csharp
using System;
using System.IO;
using System.Windows;
using System.Windows.Controls;
using System.Windows.Media;
using System.Windows.Media.Imaging;
using System.Windows.Threading;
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
            // SAME on every host: the models, their seed and the simulator
            FModel = new TRealtimeModel();
            // the toolbar items are not serialized: the shared seed
            TRealtimeModel.LoadToolbar(tbMain.Items);
            tbMain.OnItemClick = tbMain_ItemClick;
            TsgcUIPresenceModel oPresence = FModel.Presence;
            avMe.Model = oPresence;
            avTeam.Model = oPresence;
            avTeam.OnUserClick = avTeam_UserClick;
            foreach (UIElement oRow in pnlRoster.Children)
                if (oRow is Panel)
                    foreach (UIElement oControl in ((Panel)oRow).Children)
                        if (oControl is TsgcWpfPresenceControl)
                            ((TsgcWpfPresenceControl)oControl).Model = oPresence;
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
            cbTheme.SelectedIndex = 0;
            cbLevel.SelectedIndex = 0;
            TRealtimeModel.ApplyTheme(0);
            DoShowStatus();
        }
```
