# TsgcWebSocketHTTPServer - Example

From the shipped demo `04.WebSocket_Other_Samples\12.Forward_HTTP\ForwardHTTP\FRMForwardHTTP.cs`, trimmed to the parts that touch
`TsgcWebSocketHTTPServer`. Open the demo for the whole program.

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

        TsgcWebSocketHTTPServer server;
        TsgcWebSocketHTTPServer server2;
        public FRMForwardHTTP()
        {
            InitializeComponent();

            server = new TsgcWebSocketHTTPServer();
            server.OnCommandGet += server_CommandGet;
            server.OnBeforeForwardHTTP += server_BeforeForwardHTTP;

            server2 = new TsgcWebSocketHTTPServer();
            server2.OnCommandGet += server2_CommandGet;
        }
```
