# TsgcTURNServer - Example

From the shipped demo `35.P2P\03.TURN\ServerTURN\FRMServerTURN.cs`, trimmed to the parts that touch
`TsgcTURNServer`. Open the demo for the whole program.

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
using System.IO;
using esegece.sgcWebSockets;

        TsgcTURNServer turn_server;
        public FRMServerTURN()
        {
            InitializeComponent();

            turn_server = new TsgcTURNServer();
            turn_server.NotifyEvents = TwsNotifyEvent.neAsynchronous; // only for update memo, production set the value neNoSync
            turn_server.OnSTUNException += OnSTUNExceptionEvent;
            turn_server.OnSTUNRequestAuthorization += OnSTUNRequestAuthorizationEvent;

            btnStart_Click(null, null);
        }
```
