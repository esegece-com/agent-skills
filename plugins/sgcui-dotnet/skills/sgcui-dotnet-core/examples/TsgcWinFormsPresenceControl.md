# TsgcWinFormsPresenceControl - Example

From the shipped demo `Suite\Realtime\WinForms\TRealtimeForm.cs`, trimmed to the parts that touch
`TsgcWinFormsPresenceControl`. Open the demo for the whole program.

```csharp
using System;
using System.Diagnostics;
using System.Drawing;
using System.Drawing.Imaging;
using System.Threading;
using System.Windows.Forms;
using esegece.sgcDashboard;
using esegece.sgcGrid;
using esegece.sgcNavigation;
using esegece.sgcToolbar;
using esegece.sgcUICore;

        public TRealtimeForm(string aTestFile, string aSnapshotFile)
        {
            InitializeComponent();
            FTestFile = aTestFile;
            FSnapshotFile = aSnapshotFile;
            // SAME on every host: the models, their seed and the simulator
            FModel = new TRealtimeModel();
            // the toolbar items are not designer serialized: the shared seed
            TRealtimeModel.LoadToolbar(tbMain.Items);
            tbMain.OnItemClick = tbMain_ItemClick;
            TsgcUIPresenceModel oPresence = FModel.Presence;
            avMe.Model = oPresence;
            avTeam.Model = oPresence;
            avTeam.OnUserClick = avTeam_UserClick;
            foreach (Control oRow in pnlRoster.Controls)
                foreach (Control oControl in oRow.Controls)
                    if (oControl is TsgcWinFormsPresenceControl)
                        ((TsgcWinFormsPresenceControl)oControl).Model = oPresence;
            inbNotifications.Model = FModel.Notifications;
            prfEditor.Preferences = FModel.Preferences;
            tstToasts.Model = FModel.Notifications;
            tstToasts.Preferences = FModel.Preferences;
            bdgBell.Source = FModel.Notifications;
            actFeed.Model = FModel.Activity;
            actAudit.Model = FModel.Activity;
            logLink.Model = FModel.Log;
            logLink.Active = true;
            cbTheme.SelectedIndex = 0;
            cbLevel.SelectedIndex = 0;
            TRealtimeModel.ApplyTheme(0);
            DoShowStatus();
        }
```
