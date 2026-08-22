# TsgcWSAPI_Coinbase - Example

From the shipped demo `05.Crypto\09.Coinbase\Coinbase\FRMCoinbase.cs`, trimmed to the parts that touch
`TsgcWSAPI_Coinbase`. Open the demo for the whole program.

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

        TsgcWSAPI_Coinbase COINBASE;
        public FRMCoinbase()
        {
            InitializeComponent();

            WSClient = new TsgcWebSocketClient();
            WSClient.OnConnect += WSClientConnect;
            WSClient.OnMessage += WSClientMessage;
            WSClient.OnDisconnect += WSClientDisconnect;
            WSClient.OnError += WSClientError;
            WSClient.OnException += WSClientException;

            COINBASE = new TsgcWSAPI_Coinbase();
            COINBASE.OnConnect += COINBASEConnect;
            COINBASE.OnDisconnect += COINBASEDisconnect;
            COINBASE.OnCoinbaseSubscriptions += COINBASECoinbaseSubscriptions;
            COINBASE.OnCoinbaseMessage += COINBASECoinbaseMessage;
            COINBASE.OnCoinbaseError += COINBASECoinbaseError;
            COINBASE.OnCoinbaseHTTPException += COINBASECoinbaseHTTPException;
        }
```
