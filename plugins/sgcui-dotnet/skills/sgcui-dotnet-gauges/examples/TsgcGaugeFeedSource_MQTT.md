# TsgcGaugeFeedSource_MQTT - Example

From the shipped demo `Suite\Factory\FacBridge.cs`, trimmed to the parts that touch
`TsgcGaugeFeedSource_MQTT`. Open the demo for the whole program.

```csharp
using System;
using System.Collections.Generic;
using System.Windows.Forms;
using esegece.sgcCharts;
using esegece.sgcDashboard;
using esegece.sgcGauges;
using esegece.sgcGrid;
using esegece.sgcToolbar;
using esegece.sgcWebSockets;
using sgcUIDemo;

            private readonly TsgcGaugeFeedSource_MQTT FGauges;
            public FacMQTTBridge()
            {
                FClient = new TsgcWebSocketClient();
                // the events on the UI thread (the bridge is created by the
                // first Attach call, from a module constructor)
                FClient.NotifyEvents = TwsNotifyEvent.neSynchronous;
                FClient.OnError += OnClientError;
                FMQTT = new TsgcWSProtocol_MQTT_Client();
                // the own handlers first: the sources hook OnMQTTPublish too
                FMQTT.OnMQTTConnect += OnMQTTConnect;
                FMQTT.OnMQTTDisconnect += OnMQTTDisconnect;
                FMQTT.OnMQTTPublish += OnMQTTPublish;
                FMQTT.Client = FClient;
                FGauges = new TsgcGaugeFeedSource_MQTT();
                FGauges.Active = false;
                FGauges.Client = FMQTT;
                FGrid = new TsgcGridFeedSource_MQTT();
                FGrid.Active = false;
                FGrid.Topic = CS_ROOT + "alarms";
                FGrid.RowsPath = "rows";
                FGrid.KeyPath = "id";
                // the journal grid fields (FacModAlarms) from the published row keys
                FGrid.Fields.Add("Message=id");
                FGrid.Fields.Add("Asset=asset");
                FGrid.Fields.Add("Severity=severity");
                FGrid.Fields.Add("State=state");
                FGrid.Client = FMQTT;
                FTimer = new Timer();
                FTimer.Enabled = false;
                FTimer.Interval = 500;
                FTimer.Tick += OnTimer;
            }
```
