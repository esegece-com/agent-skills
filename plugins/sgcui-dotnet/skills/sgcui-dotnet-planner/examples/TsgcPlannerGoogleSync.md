# TsgcPlannerGoogleSync - Example

From the shipped demo `Suite\Portfolio\PmoBridge.cs`, trimmed to the parts that touch
`TsgcPlannerGoogleSync`. Open the demo for the whole program.

```csharp
using System;
using System.Collections.Generic;
using esegece.sgcPlanner;
using esegece.sgcWebSockets;
using sgcUIDemo;

        private static TsgcPlannerGoogleSync GGoogle;
        private static bool DoStartGoogle()
        {
            string vId = Environment.GetEnvironmentVariable("PMO_GOOGLE_CLIENT_ID") ?? "";
            string vSecret = Environment.GetEnvironmentVariable("PMO_GOOGLE_CLIENT_SECRET") ?? "";
            if ((vId == "") || (vSecret == ""))
            {
                UIDemo.SetStatus("Google Calendar needs your OAuth2 client: set PMO_GOOGLE_CLIENT_ID and " +
                    "PMO_GOOGLE_CLIENT_SECRET");
                return false;
            }
            GGoogleData = DoKeyMilestoneData();
            GGoogleClient = new TsgcHTTP_Google_Cloud_Calendar_API_Client();
            GGoogleClient.GoogleCloudOptions.OAuth2.ClientId = vId;
            GGoogleClient.GoogleCloudOptions.OAuth2.ClientSecret = vSecret;
            GGoogle = new TsgcPlannerGoogleSync();
            GGoogle.Client = GGoogleClient;
            GGoogle.CalendarId = "primary";
            GGoogle.Direction = TsgcPlannerGoogleDirection.gsdPushOnly;
            GGoogle.Data = GGoogleData;
            GGoogle.OnError = OnError;
            GGoogle.OnSyncDone = OnSyncDone;
            GGoogle.SyncAsync();
            UIDemo.SetStatus("Google Calendar: publishing " + UIDemo.IntStr(GGoogleData.Items.Count) +
                " key milestones");
            return true;
        }
```
