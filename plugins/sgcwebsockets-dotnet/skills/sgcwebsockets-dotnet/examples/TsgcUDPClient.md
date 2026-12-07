# TsgcUDPClient - Example

From the shipped demo `35.P2P\01.UDP_Server_Client\UDPClient\FRMUDPClient.cs`, trimmed to the parts that touch
`TsgcUDPClient`. Open the demo for the whole program.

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

        TsgcUDPClient client;
        public FRMUDPClient()
        {
            InitializeComponent();

            client = new TsgcUDPClient();
            client.NotifyEvents = TwsNotifyEvent.neAsynchronous;
            client.Host = "127.0.0.1";
            client.Port = 5430;
            client.DTLSOptions.ConnectTimeout = 1000;
            client.OnUDPRead += OnUDPReadEvent;
            client.OnUDPException += OnUDPExceptionEvent;
        }
```
