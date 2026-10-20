# TsgcPlannerGraphSync - Example

From the shipped demo `Planner\OutlookCalendarSync\Program.cs`, trimmed to the parts that touch
`TsgcPlannerGraphSync`. Open the demo for the whole program.

```csharp
using System;
using System.Collections.Generic;
using System.Drawing;
using System.Globalization;
using System.IO;
using System.Text;
using System.Windows.Forms;
using esegece.sgcPlanner;
using System.Threading;
using System.Threading.Tasks;
using esegece.sgcUICore;
using esegece.sgcWebSockets;

        private TsgcPlannerGraphSync FSync;
        public TFRMOutlookCalendarSync(string aTestFile)
        {
            FTestFile = aTestFile;
            Text = "sgcPlanner: Outlook Calendar sync (Microsoft Graph)";
            ClientSize = new Size(1200, 780);
            StartPosition = FormStartPosition.CenterScreen;
            DoCreateControls();
            FView.SelectedIndexChanged += (s, e) => DoViewChange();
            FScheduler.OnSelectionChange = (s) => DoShowDetails();
            FNewEvent.Click += (s, e) => DoNewEvent();
            FScheduler.Date = FTestFile != null ? new DateTime(2026, 10, 5) : DateTime.Today;
            FScheduler.ScrollToTime(FScheduler.Date.Date.AddHours(8));
#if !SGC_COMMUNITY
            DoSetSync(FTestFile != null ? (FFixture = new TFixtureGraphSync()) : new TsgcPlannerGraphSync());
            FSignIn.Click += (s, e) => DoSignIn();
            FSyncNow.Click += (s, e) => DoSyncNow();
            FAutoSync.CheckedChanged += (s, e) => DoAutoSync();
            Log("Click Sign in, or paste a Microsoft Graph access token, then Sync now.");
#else
            foreach (Control vControl in new Control[] { FSignIn, FSyncNow, FAutoSync })
                vControl.Enabled = false;
            Log("The Outlook Calendar sync is part of the sgcWebSockets bridge " +
                "(esegece.sgcPlanner.sgcWebSockets), shipped in the Registered edition only.");
#endif
            DoShowInfo();
            DoShowDetails();
            if (FTestFile != null)
            {
                ShowInTaskbar = false;
                Opacity = 0;
                Shown += (s, e) => DoRunTest();
            }
        }

        private void DoSetSync(TsgcPlannerGraphSync aSync)
        {
            FSync = aSync;
            FSync.Data = FData;
            FSync.OnConflict = DoConflict;
            FSync.OnError = DoError;
            FSync.OnGetToken = DoGetToken;
            FSync.OnSyncDone = DoSyncDone;
            FSync.Active = true;
        }
```
