# TsgcWSAPI_Bitstamp - Example

From the shipped demo `05.Crypto\02.Bitstamp\Bitstamp\FRMBitstamp.cs`, trimmed to the parts that touch
`TsgcWSAPI_Bitstamp`. Open the demo for the whole program.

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

        TsgcWSAPI_Bitstamp BITSTAMP;
        public FRMBitstamp()
        {
            InitializeComponent();

            WSClient = new TsgcWebSocketClient();
            WSClient.OnConnect += WSClientConnect;
            WSClient.OnMessage += WSClientMessage;
            WSClient.OnDisconnect += WSClientDisconnect;
            WSClient.OnError += WSClientError;
            WSClient.OnException += WSClientException;

            BITSTAMP = new TsgcWSAPI_Bitstamp();
            BITSTAMP.OnConnect += BITSTAMPConnect;
            BITSTAMP.OnDisconnect += BITSTAMPDisconnect;
            BITSTAMP.OnMessage += BITSTAMPMessage;
        }
```
