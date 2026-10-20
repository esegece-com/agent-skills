# TsgcPlannerCalDAVSync - Example

From the shipped demo `Planner\CalDAVSync\Program.cs`, trimmed to the parts that touch
`TsgcPlannerCalDAVSync`. Open the demo for the whole program.

```csharp
using System;
using System.Collections.Generic;
using System.Drawing;
using System.Globalization;
using System.IO;
using System.Windows.Forms;
using esegece.sgcPlanner;
using System.Reflection;
using System.Threading;
using esegece.sgcWebSockets;

        private TsgcPlannerCalDAVSync FSync;
        public TFRMCalDAVSync(string aTestFile)
        {
            FTestFile = aTestFile;
            Text = "sgcPlanner CalDAVSync: two-way sync with a CalDAV calendar";
            ClientSize = new Size(1100, 760);
            StartPosition = FormStartPosition.CenterScreen;
            DoCreateControls();
#if SGC_PLANNER_ADVANCED
            DoSetSync(new TsgcPlannerCalDAVSync());
            FSyncNow.Click += (s, e) => DoSyncNow();
            FAutoSync.CheckedChanged += (s, e) => DoAutoSync();
            Log("Type the URL of the calendar collection, the user name and the password, then Sync now.");
#else
            foreach (Control vControl in new Control[] { FSyncNow, FAutoSync })
                vControl.Enabled = false;
            Log("The CalDAV sync (TsgcPlannerCalDAVSync) is an advanced feature of the sgcWebSockets bridge " +
                "(esegece.sgcPlanner.sgcWebSockets), shipped in the Registered edition only.");
#endif
            DoShowInfo();
            if (FTestFile != null)
            {
                ShowInTaskbar = false;
                Opacity = 0;
                Shown += (s, e) => DoRunTest();
            }
        }

        private void DoSetSync(TsgcPlannerCalDAVSync aSync)
        {
            if (FSync != null)
                FSync.Dispose();
            FSync = aSync;
            FSync.Data = FData;
            FSync.OnConflict = DoConflict;
            FSync.OnError = (s, aError) => { FErrors++; Log("Error: " + aError); DoShowInfo(); };
            FSync.OnSyncDone = DoSyncDone;
        }
```
