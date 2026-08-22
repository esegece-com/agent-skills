# TsgcWSAPI_Huobi - Example

From the shipped demo `05.Crypto\03.Huobi\Huobi\FRMHuobi.cs`, trimmed to the parts that touch
`TsgcWSAPI_Huobi`. Open the demo for the whole program.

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

        TsgcWSAPI_Huobi HUOBI;
        public FRMHuobi()
        {
            InitializeComponent();

            WSClient = new TsgcWebSocketClient();
            WSClient.OnConnect += WSClientConnect;
            WSClient.OnMessage += WSClientMessage;
            WSClient.OnDisconnect += WSClientDisconnect;
            WSClient.OnError += WSClientError;
            WSClient.OnException += WSClientException;

            HUOBI = new TsgcWSAPI_Huobi();
            HUOBI.OnConnect += HUOBIConnect;
            HUOBI.OnDisconnect += HUOBIDisconnect;
            HUOBI.OnHuobiSubscribed += HUOBIHuobiSubscribed;
            HUOBI.OnHuobiUnSubscribed += HUOBIHuobiUnSubscribed;
            HUOBI.OnHuobiUpdate += HUOBIHuobiUpdate;
            HUOBI.OnHuobiError += HUOBIHuobiError;
        }
```
