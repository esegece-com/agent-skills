# TsgcWSAPI_CryptoCom - Example

From the shipped demo `05.Crypto\19.CryptoCom\CryptoCom\FRMCryptoCom.cs`, trimmed to the parts that touch
`TsgcWSAPI_CryptoCom`. Open the demo for the whole program.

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

        TsgcWSAPI_CryptoCom CryptoCom;
        public FRMCryptoCom()
        {
            InitializeComponent();

            WSClient = new TsgcWebSocketClient();
            WSClient.OnConnect += WSClientConnect;
            WSClient.OnMessage += WSClientMessage;
            WSClient.OnDisconnect += WSClientDisconnect;
            WSClient.OnError += WSClientError;
            WSClient.OnException += WSClientException;

            CryptoCom = new TsgcWSAPI_CryptoCom();
            CryptoCom.OnConnect += CryptoComConnect;
            CryptoCom.OnDisconnect += CryptoComDisconnect;
        }
```
