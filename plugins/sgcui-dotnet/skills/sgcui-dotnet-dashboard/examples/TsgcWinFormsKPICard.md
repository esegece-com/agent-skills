# TsgcWinFormsKPICard - Example

From the shipped demo `Dashboard\LiveKPI\Program.cs`, trimmed to the parts that touch
`TsgcWinFormsKPICard`. Open the demo for the whole program.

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

        private readonly TsgcWinFormsKPICard kpiPrice;
        private readonly TsgcWinFormsKPICard kpiVolume;
        private readonly TsgcWinFormsKPICard kpiSpread;
        private TsgcWinFormsKPICard DoAddKPI(string aTitle, int aCol, string aCardTitle, string aIcon, string aFooter,
            uint aAccent)
        {
            TsgcWinFormsKPICard oCard = new TsgcWinFormsKPICard { Title = aCardTitle, Icon = aIcon,
                FooterText = aFooter, AccentColor = aAccent, Dock = DockStyle.Fill };
            TsgcWinFormsDashboardTile oTile = new TsgcWinFormsDashboardTile();
            oTile.Title = aTitle;
            oTile.SetCell(sgcDashboard_Layout.sgcDashboardCell(aCol, 0, 4, 2));
            oTile.Controls.Add(oCard);
            Dashboard.Controls.Add(oTile);
            return oCard;
        }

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
