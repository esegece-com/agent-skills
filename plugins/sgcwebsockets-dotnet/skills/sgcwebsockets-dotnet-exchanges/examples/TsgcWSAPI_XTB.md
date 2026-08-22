# TsgcWSAPI_XTB - Example

From the shipped demo `05.Crypto\13.XTB\XTB\FRMXTB.cs`, trimmed to the parts that touch
`TsgcWSAPI_XTB`. Open the demo for the whole program.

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

        TsgcWSAPI_XTB XTB;
        public FRMXTB()
        {
            InitializeComponent();

            WSClient = new TsgcWebSocketClient();
            WSClient.OnConnect += WSClientConnect;
            WSClient.OnMessage += WSClientMessage;
            WSClient.OnDisconnect += WSClientDisconnect;
            WSClient.OnError += WSClientError;
            WSClient.OnException += WSClientException;

            XTB = new TsgcWSAPI_XTB();
            XTB.OnConnect += XTBConnect;
            XTB.OnDisconnect += XTBDisconnect;
            XTB.OnXTBConnect += XTBXTBConnect;
            XTB.OnXTBMessage += XTBXTBMessage;
            XTB.OnXTBError += XTBXTBError;
        }
```
