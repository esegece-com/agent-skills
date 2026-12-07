# TsgcWSAPI_Binance - Example

From the shipped demo `04.WebSocket_Other_Samples\08.Binance_Console\BinanceConsole\FRMBinanceConsole.cs`, trimmed to the parts that touch
`TsgcWSAPI_Binance`. Open the demo for the whole program.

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

        TsgcWSAPI_Binance Binance;
        public FRMBinanceConsole()
        {
            InitializeComponent();

            txtSymbol.Text = "BNBBTC";

            WSClient = new TsgcWebSocketClient();

            Binance = new TsgcWSAPI_Binance();
            Binance.Client = WSClient;

            WSClient.OnConnect += Binance_OnConnect;
            WSClient.OnDisconnect += Binance_OnDisconnect;
            WSClient.OnMessage += Binance_OnMessage;
            WSClient.OnError += Binance_OnError;
        }
```
