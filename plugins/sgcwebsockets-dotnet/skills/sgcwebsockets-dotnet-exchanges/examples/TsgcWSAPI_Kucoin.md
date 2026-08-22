# TsgcWSAPI_Kucoin - Example

From the shipped demo `05.Crypto\11.Kucoin\Kucoin\FRMKucoin.cs`, trimmed to the parts that touch
`TsgcWSAPI_Kucoin`. Open the demo for the whole program.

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

        TsgcWSAPI_Kucoin KUCOIN;
        TsgcWSAPI_Kucoin_Futures KUCOINFUT;
        public FRMKucoin()
        {
            InitializeComponent();

            WSClient = new TsgcWebSocketClient();
            WSClient.OnConnect += WSClientConnect;
            WSClient.OnMessage += WSClientMessage;
            WSClient.OnDisconnect += WSClientDisconnect;
            WSClient.OnError += WSClientError;
            WSClient.OnException += WSClientException;

            KUCOIN = new TsgcWSAPI_Kucoin();
            KUCOINFUT = new TsgcWSAPI_Kucoin_Futures();
        }
```
