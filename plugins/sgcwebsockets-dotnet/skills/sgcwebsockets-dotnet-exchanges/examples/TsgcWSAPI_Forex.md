# TsgcWSAPI_Forex - Example

From the shipped demo `05.Crypto\22.Forex\Forex\FRMForex.cs`, trimmed to the parts that touch
`TsgcWSAPI_Forex`. Open the demo for the whole program.

```csharp
using System;
using System.Collections.Generic;
using System.Globalization;
using System.IO;
using System.Text;
using System.Windows.Forms;
using esegece.sgcWebSockets;

        private TsgcWSAPI_Forex oForex;
        public FRMForex()
        {
            InitializeComponent();

            oClient = new TsgcWebSocketClient();
            oForex = new TsgcWSAPI_Forex();
            // Note: the Forex facade wires up its own internal Lightstreamer
            // transport; the TsgcWebSocketClient stays available for callers
            // that want its design-time surface (matches the Delphi demo).

            oForex.OnForexConnect += oForex_OnForexConnect;
            oForex.OnForexDisconnect += oForex_OnForexDisconnect;
            oForex.OnForexException += oForex_OnForexException;
            oForex.OnForexPriceTick += oForex_OnForexPriceTick;
            oForex.OnForexOrderUpdate += oForex_OnForexOrderUpdate;
            oForex.OnForexPositionUpdate += oForex_OnForexPositionUpdate;
            oForex.OnForexAccountMargin += oForex_OnForexAccountMargin;
            oForex.OnForexQuote += oForex_OnForexQuote;
            oForex.OnForexSubscribe += oForex_OnForexSubscribe;
            oForex.OnForexUnsubscribe += oForex_OnForexUnsubscribe;
        }
```
