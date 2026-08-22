# TsgcWSAPI_Deribit - Example

From the shipped demo `05.Crypto\18.Deribit\Deribit\FRMDeribit.cs`, trimmed to the parts that touch
`TsgcWSAPI_Deribit`. Open the demo for the whole program.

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

        TsgcWSAPI_Deribit Deribit;
        public FRMDeribit()
        {
            InitializeComponent();

            WSClient = new TsgcWebSocketClient();
            WSClient.OnConnect += WSClientConnect;
            WSClient.OnMessage += WSClientMessage;
            WSClient.OnDisconnect += WSClientDisconnect;
            WSClient.OnError += WSClientError;
            WSClient.OnException += WSClientException;

            Deribit = new TsgcWSAPI_Deribit();
            Deribit.OnConnect += DeribitConnect;
            Deribit.OnDisconnect += DeribitDisconnect;
        }
```
