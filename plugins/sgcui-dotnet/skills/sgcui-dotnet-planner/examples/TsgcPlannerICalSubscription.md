# TsgcPlannerICalSubscription - Example

From the shipped demo `Suite\Portfolio\PmoBridge.cs`, trimmed to the parts that touch
`TsgcPlannerICalSubscription`. Open the demo for the whole program.

```csharp
using System;
using System.Collections.Generic;
using esegece.sgcPlanner;
using esegece.sgcWebSockets;
using sgcUIDemo;

        private static TsgcPlannerICalSubscription GICal;
        private static bool DoStartICal()
        {
            string vURL = Environment.GetEnvironmentVariable("PMO_ICAL_URL") ?? "";
            if (vURL == "")
            {
                UIDemo.SetStatus("iCal URL: set PMO_ICAL_URL to a calendar subscription");
                return false;
            }
            GICal = new TsgcPlannerICalSubscription();
            GICal.URL = vURL;
            GICal.Data = Pmo.Data.Planner;
            GICal.OnError = OnError;
            GICal.OnRefreshed = OnRefreshed;
            GICal.Active = true;
            GICal.RefreshAsync();
            UIDemo.SetStatus("iCal URL: reading " + vURL);
            return true;
        }
```
