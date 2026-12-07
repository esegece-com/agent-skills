# TsgcUDPServer - Example

From the shipped demo `35.P2P\01.UDP_Server_Client\UDPServer\FRMUDPServer.cs`, trimmed to the parts that touch
`TsgcUDPServer`. Open the demo for the whole program.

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

        TsgcUDPServer server;
        public FRMUDPServer()
        {
            InitializeComponent();

            server = new TsgcUDPServer();
            // the Delphi demo uses neNoSync and marshals the log through
            // sgcSyncMessages; DoLog below does the same with Control.Invoke
            server.NotifyEvents = TwsNotifyEvent.neNoSync;
            server.OnStartup += OnStartupEvent;
            server.OnShutdown += OnShutdownEvent;
            server.OnUDPRead += OnUDPReadEvent;
            server.OnUDPException += OnUDPExceptionEvent;

            btnStart_Click(null, null);
        }
```
