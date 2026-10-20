# TsgcDashboardSource_WebSocket - Example

From the shipped demo `Dashboard\LiveKPI\Program.cs`, trimmed to the parts that touch
`TsgcDashboardSource_WebSocket`. Open the demo for the whole program.

```csharp
using System;
using System.Collections.Generic;
using System.Drawing;
using System.Globalization;
using System.IO;
using System.Windows.Forms;
using esegece.sgcDashboard;
using esegece.sgcUICore;
using System.Net;
using System.Net.Sockets;
using esegece.sgcWebSockets;

        private readonly TsgcDashboardSource_WebSocket srcPrice;
        private readonly TsgcDashboardSource_WebSocket srcVolume;
        private readonly TsgcDashboardSource_WebSocket srcSpread;
        private TsgcDashboardSource_WebSocket DoAddSource(TsgcWinFormsKPICard aCard, string aPath, string aFormat)
        {
            TsgcDashboardSource_WebSocket oSource = new TsgcDashboardSource_WebSocket();
            oSource.Card = aCard;
            oSource.ValuePath = aPath;
            oSource.ValueFormat = aFormat;
            oSource.Client = WSClient;
            return oSource;
        }
```
