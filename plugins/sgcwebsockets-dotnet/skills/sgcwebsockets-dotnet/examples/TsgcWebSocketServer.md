# TsgcWebSocketServer - Example

From the shipped demo `04.WebSocket_Other_Samples\05.Proxy_Server\Proxy\FRMProxy.cs`, trimmed to the parts that touch
`TsgcWebSocketServer`. Open the demo for the whole program.

```csharp
using System;
using System.Collections.Generic;
using System.ComponentModel;
using System.Data;
using System.Drawing;
using System.Linq;
using System.Text;
using System.Windows.Forms;
using System.Diagnostics;
using esegece.sgcWebSockets;

        TsgcWebSocketServer WSServer;
        public FRMProxy()
        {
            InitializeComponent();

            WSServer = new TsgcWebSocketServer();
            WSServer.Port = 5421;

            btnStart_Click(null, null);
        }
```
