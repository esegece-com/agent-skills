# TsgcWSPServer_sgc - Example

From the shipped demo `02.WebSocket_Protocols\01.SGC_Generic_PubSub_Protocol\ServerPubSub\FRMServerPubSub.cs`, trimmed to the parts that touch
`TsgcWSPServer_sgc`. Open the demo for the whole program.

```csharp
using System;
using System.Collections.Generic;
using System.ComponentModel;
using System.Data;
using System.Drawing;
using System.Linq;
using System.Text;
using System.Windows.Forms;
using esegece.sgcWebSockets;

        private TsgcWSPServer_sgc WSPPROTOCOL;
        public FRMServerPubSub()
        {
            InitializeComponent();

            WSServer = new TsgcWebSocketHTTPServer();
            WSPPROTOCOL = new TsgcWSPServer_sgc();
            WSPPROTOCOL.Server = WSServer;

            WSPPROTOCOL.OnConnect += WSPPROTOCOLConnect;
            WSPPROTOCOL.OnDisconnect += WSPPROTOCOLDisconnect;
            WSPPROTOCOL.OnMessage += WSPPROTOCOLMessage;
            WSPPROTOCOL.OnError += WSPPROTOCOLError;
            // TODO: Not available in current API - OnAcknowledgment not on server
            // WSPPROTOCOL.OnAcknowledgment += WSPPROTOCOLAcknowledgment;
            WSPPROTOCOL.OnNotification += WSPPROTOCOLNotification;
            WSPPROTOCOL.OnRPC += WSPPROTOCOLRPC;
            WSPPROTOCOL.OnSubscription += WSPPROTOCOLSubscription;
            WSPPROTOCOL.OnUnSubscription += WSPPROTOCOLUnSubscription;

            btnStart.Click += btnStartClick;
            btnStop.Click += btnStopClick;

            cboQoSLevel.Items.AddRange(new object[] { "QoSLevel0", "QoSLevel1", "QoSLevel2" });
            cboQoSLevel.SelectedIndex = 0;

            btnStart.PerformClick();
        }
```
