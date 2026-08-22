# TsgcWSAPI_Bitmex - Example

From the shipped demo `05.Crypto\06.Bitmex\Bitmex\FRMBitmex.cs`, trimmed to the parts that touch
`TsgcWSAPI_Bitmex`. Open the demo for the whole program.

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

        TsgcWSAPI_Bitmex BITMEX;
        public FRMBitmex()
        {
            InitializeComponent();

            WSClient = new TsgcWebSocketClient();
            WSClient.OnConnect += WSClientConnect;
            WSClient.OnMessage += WSClientMessage;
            WSClient.OnDisconnect += WSClientDisconnect;
            WSClient.OnError += WSClientError;
            WSClient.OnException += WSClientException;

            BITMEX = new TsgcWSAPI_Bitmex();
            BITMEX.OnConnect += BITMEXConnect;
            BITMEX.OnDisconnect += BITMEXDisconnect;
            BITMEX.OnBitmexConnect += BITMEXBitmexConnect;
            BITMEX.OnBitmexSubscribed += BITMEXBitmexSubscribed;
            BITMEX.OnBitmexUnsubscribed += BITMEXBitmexUnsubscribed;
            BITMEX.OnBitmexMessage += BITMEXBitmexMessage;
            BITMEX.OnBitmexAuthenticated += BITMEXBitmexAuthenticated;
            BITMEX.OnBitmexError += BITMEXBitmexError;
        }
```
