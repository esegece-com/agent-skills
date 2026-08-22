# TsgcWSAPI_GateIO - Example

From the shipped demo `05.Crypto\17.GateIO\GateIO\FRMGateIO.cs`, trimmed to the parts that touch
`TsgcWSAPI_GateIO`. Open the demo for the whole program.

```csharp
using System;
using System.Collections.Generic;
using System.ComponentModel;
using System.Data;
using System.Drawing;
using System.Globalization;
using System.Linq;
using System.Text;
using System.Windows.Forms;
using esegece.sgcWebSockets;

        TsgcWSAPI_GateIO GateIO;
        public FRMGateIO()
        {
            InitializeComponent();

            WSClient = new TsgcWebSocketClient();
            WSClient.OnConnect += WSClientConnect;
            WSClient.OnMessage += WSClientMessage;
            WSClient.OnDisconnect += WSClientDisconnect;
            WSClient.OnError += WSClientError;
            WSClient.OnException += WSClientException;

            GateIO = new TsgcWSAPI_GateIO();
            GateIO.OnConnect += GateIOConnect;
            GateIO.OnDisconnect += GateIODisconnect;
        }
```
