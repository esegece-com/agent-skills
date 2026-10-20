# TsgcGridFeedSource_WebSocket - Example

From the shipped demo `Suite\Fleet\FltBridge.cs`, trimmed to the parts that touch
`TsgcGridFeedSource_WebSocket`. Open the demo for the whole program.

```csharp
using System;
using System.Drawing;
using System.Windows.Forms;
using esegece.sgcDashboard;
using esegece.sgcGrid;
using esegece.sgcToolbar;
using esegece.sgcUICore;
using esegece.sgcWebSockets;
using sgcUIDemo;

            private readonly TsgcGridFeedSource_WebSocket FGridSource;
            public FltTelemetryBridge()
            {
                FClient = new TsgcWebSocketClient();
                // the events reach the UI thread (the sources write controls)
                FClient.NotifyEvents = TwsNotifyEvent.neSynchronous;
                FClient.OnConnect += OnClientConnect;
                FClient.OnDisconnect += OnClientDisconnect;
                FClient.OnError += OnClientError;
                // the own handler first: the sources hook OnMessage after it
                FClient.OnMessage += OnClientMessage;
                FGridSource = new TsgcGridFeedSource_WebSocket();
                FGridSource.Active = false;
                FGridSource.RowsPath = "vehicles";
                FGridSource.KeyPath = "id";
                for (int i = 0; i < 4; i++)
                {
                    FCardSources[i] = new TsgcDashboardSource_WebSocket();
                    FCardSources[i].Active = false;
                    FCardSources[i].ValuePath = CS_KPI_PATHS[i];
                    FCardSources[i].ValueFormat = CS_KPI_FORMATS[i];
                }
            }
```
