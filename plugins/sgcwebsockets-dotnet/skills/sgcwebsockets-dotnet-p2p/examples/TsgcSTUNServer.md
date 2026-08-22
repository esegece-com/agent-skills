# TsgcSTUNServer - Example

From the shipped demo `35.P2P\02.STUN\ServerSTUN\FRMServerSTUN.cs`, trimmed to the parts that touch
`TsgcSTUNServer`. Open the demo for the whole program.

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

        TsgcSTUNServer stun_server;
        public FRMServerSTUN()
        {
            InitializeComponent();

            stun_server = new TsgcSTUNServer();
            stun_server.NotifyEvents = TwsNotifyEvent.neAsynchronous; // only for update memo, production set the value neNoSync
            stun_server.OnSTUNException += OnSTUNExceptionEvent;

            btnStart_Click(null, null);
        }
```
