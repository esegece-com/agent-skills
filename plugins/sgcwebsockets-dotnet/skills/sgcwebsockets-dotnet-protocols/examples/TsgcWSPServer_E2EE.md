# TsgcWSPServer_E2EE - Example

From the shipped demo `02.WebSocket_Protocols\12.E2EE\ServerE2EE\FRMServerE2EE.cs`, trimmed to the parts that touch
`TsgcWSPServer_E2EE`. Open the demo for the whole program.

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

        private TsgcWSPServer_E2EE WSPE2EE;
        public FRMServerE2EE()
        {
            InitializeComponent();

            WSServer = new TsgcWebSocketHTTPServer();
            WSServer.Port = 80;

            WSPE2EE = new TsgcWSPServer_E2EE();
            WSPE2EE.Server = WSServer;

            WSPE2EE.OnE2EEMessageIn += WSPE2EEE2EEMessageIn;
            WSPE2EE.OnE2EEMessageOut += WSPE2EEE2EEMessageOut;

            btnStart.Click += btnStartClick;
            btnStop.Click += btnStopClick;

            btnStart.PerformClick();
        }
```
