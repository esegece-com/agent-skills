# TsgcNotificationPreferences - Example

From the shipped demo `Suite\Realtime\Shared\TRealtimeModel.cs`, trimmed to the parts that touch
`TsgcNotificationPreferences`. Open the demo for the whole program.

```csharp
using System;
using System.Globalization;
using esegece.sgcDashboard;
using esegece.sgcGrid;
using esegece.sgcNavigation;
using esegece.sgcToolbar;
using esegece.sgcUICore;

        private readonly TsgcNotificationPreferences FPreferences;
        public TRealtimeModel()
        {
            FPresence = new TsgcUIPresenceModel();
            FPresence.OnStatusChange = DoStatusChange;
            FNotifications = new TsgcNotificationModel();
            FNotifications.OnGetTime = DoNotificationTime;
            FPreferences = new TsgcNotificationPreferences();
            FPreferences.Categories.Add("ops", "Operations");
            FPreferences.Categories.Add("deploy", "Deployments");
            FPreferences.Categories.Add("security", "Security");
            FActivity = new TsgcDashboardActivityModel();
            DoAddVerb("deploy", "deployed");
            DoAddVerb("restart", "restarted");
            DoAddVerb("update", "updated");
            DoAddVerb("approve", "approved a change of");
            DoAddVerb("login", "signed in to");
            FActivity.Presence = FPresence;
            FActivity.OnGetNow = DoActivityNow;
            FLog = new TsgcGridLogModel();
            FLog.Capacity = CS_RT_LOG_CAPACITY;
            FLog.OnGetTime = DoLogTime;
            FSim = new TRealtimeSim(TRealtimeSim.CS_RT_SEED);
            FSim.Presence = FPresence;
            FSim.Notifications = FNotifications;
            FSim.Activity = FActivity;
            FSim.Log = FLog;
            FSim.LoadSeed();
        }
```
