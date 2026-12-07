# TsgcWSPServer_RTCPeerConnection - Example

From the shipped demo `35.P2P\05.RTCPeerConnection\RTCWebSocketServer\FRMRTCWebSocketServer.cs`, trimmed to the parts that touch
`TsgcWSPServer_RTCPeerConnection`. Open the demo for the whole program.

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

        TsgcWSPServer_RTCPeerConnection rtc;
        public FRMRTCWebSocketServer()
        {
            InitializeComponent();

            WSServer = new TsgcWebSocketServer();
            WSServer.Port = 5555;
            WSServer.NotifyEvents = TwsNotifyEvent.neAsynchronous;

            rtc = new TsgcWSPServer_RTCPeerConnection();
            rtc.OnConnect += OnConnectEvent;
            rtc.OnDisconnect += OnDisconnectEvent;
            rtc.OnError += OnErrorEvent;
            rtc.Server = WSServer;

            btnStart_Click(null, null);
        }
```
