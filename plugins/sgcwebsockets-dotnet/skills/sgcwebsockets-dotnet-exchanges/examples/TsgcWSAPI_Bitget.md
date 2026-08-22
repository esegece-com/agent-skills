# TsgcWSAPI_Bitget - Example

From the shipped demo `05.Crypto\16.Bitget\Bitget\FRMBitget.cs`, trimmed to the parts that touch
`TsgcWSAPI_Bitget`. Open the demo for the whole program.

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

        TsgcWSAPI_Bitget Bitget;
        public FRMBitget()
        {
            InitializeComponent();

            WSClient = new TsgcWebSocketClient();
            WSClient.OnConnect += WSClientConnect;
            WSClient.OnMessage += WSClientMessage;
            WSClient.OnDisconnect += WSClientDisconnect;
            WSClient.OnError += WSClientError;
            WSClient.OnException += WSClientException;

            Bitget = new TsgcWSAPI_Bitget();
            Bitget.OnConnect += BitgetConnect;
            Bitget.OnDisconnect += BitgetDisconnect;
        }
```
