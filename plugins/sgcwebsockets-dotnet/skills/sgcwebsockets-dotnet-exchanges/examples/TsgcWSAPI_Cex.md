# TsgcWSAPI_Cex - Example

From the shipped demo `05.Crypto\04.Cex\Cex\FRMCex.cs`, trimmed to the parts that touch
`TsgcWSAPI_Cex`. Open the demo for the whole program.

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

        TsgcWSAPI_Cex CEX;
        public FRMCex()
        {
            InitializeComponent();

            WSClient = new TsgcWebSocketClient();
            WSClient.OnConnect += WSClientConnect;
            WSClient.OnMessage += WSClientMessage;
            WSClient.OnDisconnect += WSClientDisconnect;
            WSClient.OnError += WSClientError;
            WSClient.OnException += WSClientException;

            CEX = new TsgcWSAPI_Cex();
            CEX.OnCexConnect += CEXCexConnect;
            CEX.OnCexSubscribed += CEXCexSubscribed;
            CEX.OnCexMessage += CEXCexMessage;
            CEX.OnCexAuthenticated += CEXCexAuthenticated;
            CEX.OnCexError += CEXCexError;
            CEX.OnCexDisconnecting += CEXCexDisconnecting;
            CEX.OnCexDisconnect += CEXCexDisconnect;
            CEX.OnDisconnect += CEXDisconnect;
        }
```
