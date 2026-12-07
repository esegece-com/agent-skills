# TsgcWSPServer_Presence - Example

From the shipped demo `02.WebSocket_Protocols\03.Presence_Protocol\ServerPresence\FRMServerPresence.cs`, trimmed to the parts that touch
`TsgcWSPServer_Presence`. Open the demo for the whole program.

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

        private TsgcWSPServer_Presence Presence;
        public FRMServerPresence()
        {
            InitializeComponent();
            chkBase64.Checked = true;

            Server = new TsgcWebSocketHTTPServer();
            Presence = new TsgcWSPServer_Presence();
            Presence.Server = Server;

            Presence.OnNewMember += PresenceNewMember;
            Presence.OnRemoveMember += PresenceRemoveMember;

            Server.OnStartup += ServerStartup;
            Server.OnShutdown += ServerShutdown;

            btnStart.Click += btnStartClick;
            btnStop.Click += btnStopClick;
        }
```
