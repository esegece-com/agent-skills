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

            Binance = new TsgcWSAPI_Binance();
            Binance.OnConnect += Binance_OnConnect;
            Binance.OnDisconnect += Binance_OnDisconnect;
            Binance.OnMessage += Binance_OnMessage;
            Binance.OnError += Binance_OnError;
        }
```
