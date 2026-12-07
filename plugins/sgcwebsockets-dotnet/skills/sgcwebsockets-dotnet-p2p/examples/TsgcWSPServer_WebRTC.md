# TsgcWSPServer_WebRTC - Example

From the shipped demo `30.WebRTC_Protocol\01.WebRTC\WebRTC\FRMWebRTC.cs`, trimmed to the parts that touch
`TsgcWSPServer_WebRTC`. Open the demo for the whole program.

```csharp
using System;
using System.Collections.Generic;
using System.ComponentModel;
using System.Data;
using System.Drawing;
using System.Linq;
using System.Text;
using System.Windows.Forms;
using System.IO;
using esegece.sgcWebSockets;

        TsgcWSPServer_WebRTC webrtc;
        public FRMWebRTC()
        {
            InitializeComponent();

            server = new TsgcWebSocketHTTPServer();
            server.OnStartup += OnStartupEvent;
            server.OnConnect += OnConnectEvent;
            server.OnDisconnect += OnDisconnectEvent;
            server.OnException += OnExceptionEvent;
            server.OnError += OnErrorEvent;
            server.OnCommandGet += OnCommandGetEvent;
            server.OnShutdown += OnShutdownEvent;

            webrtc = new TsgcWSPServer_WebRTC();
            webrtc.OnRawMessage += OnWebRTCMessageEvent; // NOTE: managed library exposes OnRawMessage (ref bool Handled) instead of OnMessage
            webrtc.Server = server;

            btnStart_Click(null, null);
        }
```
