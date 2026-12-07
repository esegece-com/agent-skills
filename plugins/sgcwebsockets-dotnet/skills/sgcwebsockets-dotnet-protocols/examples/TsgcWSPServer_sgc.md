# TsgcWSPServer_sgc - Example

From the shipped demo `04.WebSocket_Other_Samples\07.DevExtreme_Grid\DevExtreme\FRMDevExtreme.cs`, trimmed to the parts that touch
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
using System.Diagnostics;
using esegece.sgcWebSockets;

        TsgcWSPServer_sgc WSPServer;
        public FRMDevExtreme()
        {
            InitializeComponent();

            rnd = new Random();

            WSServer = new TsgcWebSocketServer();
            WSServer.Port = 5413;

            WSPServer = new TsgcWSPServer_sgc();
            WSPServer.Server = WSServer;
            WSPServer.OnConnect += WSPServer_Connect;
            WSPServer.OnDisconnect += WSPServer_Disconnect;
            WSPServer.OnMessage += WSPServer_Message;
            WSPServer.OnError += WSPServer_Error;

            Timer1 = new Timer();
            Timer1.Interval = 250;
            Timer1.Enabled = false;
            Timer1.Tick += Timer1_Tick;

            CreateQuotesTable();

            btnStart_Click(null, null);
        }
```
