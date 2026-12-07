# TsgcWSAPI_SignalR - Example

From the shipped demo `02.WebSocket_Protocols\07.SignalR\SignalR\FRMSignalR.cs`, trimmed to the parts that touch
`TsgcWSAPI_SignalR`. Open the demo for the whole program.

```csharp
using System;
using System.Collections.Generic;
using System.ComponentModel;
using System.Data;
using System.Drawing;
using System.Linq;
using System.Text;
using System.Text.Json;
using System.Windows.Forms;
using esegece.sgcWebSockets;

        private TsgcWSAPI_SignalR SignalR;
        public FRMSignalR()
        {
            InitializeComponent();

            WSClient = new TsgcWebSocketClient();
            SignalR = new TsgcWSAPI_SignalR();
            SignalR.Client = WSClient;

            SignalR.OnConnect += SignalRSignalRConnect;
            SignalR.OnDisconnect += SignalRSignalRDisconnect;
            SignalR.OnError += SignalRSignalRError;
            SignalR.OnMessage += SignalRSignalRMessage;
            SignalR.OnSignalRResult += SignalRSignalRResult;

            btnConnect.Click += btnConnectClick;
            btnDisconnect.Click += btnDisconnectClick;
            btnSendMessage.Click += btnSendMessageClick;
            btnJoin.Click += btnJoinClick;
            btnLeave.Click += btnLeaveClick;
        }
```
