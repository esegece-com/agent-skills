# TsgcWSAPI_CexPlus - Example

From the shipped demo `05.Crypto\05.CexPlus\CexPlus\FRMCexPlus.cs`, trimmed to the parts that touch
`TsgcWSAPI_CexPlus`. Open the demo for the whole program.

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

        TsgcWSAPI_CexPlus CEX_PLUS;
        public FRMCexPlus()
        {
            InitializeComponent();

            WSClient = new TsgcWebSocketClient();
            WSClient.OnConnect += WSClientConnect;
            WSClient.OnMessage += WSClientMessage;
            WSClient.OnDisconnect += WSClientDisconnect;
            WSClient.OnError += WSClientError;
            WSClient.OnException += WSClientException;

            CEX_PLUS = new TsgcWSAPI_CexPlus();
            CEX_PLUS.OnCexPlusConnect += CEX_PLUSCexPlusConnect;
            CEX_PLUS.OnCexPlusSubscribed += CEX_PLUSCexPlusSubscribed;
            CEX_PLUS.OnCexPlusMessage += CEX_PLUSCexPlusMessage;
            CEX_PLUS.OnCexPlusAuthenticated += CEX_PLUSCexPlusAuthenticated;
            CEX_PLUS.OnCexPlusError += CEX_PLUSCexPlusError;
            CEX_PLUS.OnCexPlusDisconnecting += CEX_PLUSCexPlusDisconnecting;
            CEX_PLUS.OnCexPlusDisconnect += CEX_PLUSCexPlusDisconnect;
            CEX_PLUS.OnDisconnect += CEX_PLUSDisconnect;
        }
```
