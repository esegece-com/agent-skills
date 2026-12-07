# TsgcWebSocketProxyServer - Example

From the shipped demo `04.WebSocket_Other_Samples\05.Proxy_Server\ServerProxy\FRMServerProxy.cs`, trimmed to the parts that touch
`TsgcWebSocketProxyServer`. Open the demo for the whole program.

```csharp
using System;
using System.Windows.Forms;
using esegece.sgcWebSockets;

        private TsgcWebSocketProxyServer WSServer;
        public FRMServerProxy()
        {
            InitializeComponent();

            WSServer = new TsgcWebSocketProxyServer();
            WSServer.OnConnect += WSServerConnect;
            WSServer.OnDisconnect += WSServerDisconnect;
            WSServer.OnError += WSServerError;

            btnStart.Click += btnStartClick;
            btnStop.Click += btnStopClick;

            cboMessageType.Items.AddRange(new object[] { "Text", "Binary" });
            cboMessageType.SelectedIndex = 0;

            btnStart.PerformClick();
        }
```
