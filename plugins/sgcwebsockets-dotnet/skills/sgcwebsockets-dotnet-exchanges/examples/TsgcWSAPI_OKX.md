# TsgcWSAPI_OKX - Example

From the shipped demo `05.Crypto\12.OKX\OKX\FRMOKX.cs`, trimmed to the parts that touch
`TsgcWSAPI_OKX`. Open the demo for the whole program.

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

        TsgcWSAPI_OKX OKX;
        public FRMOKX()
        {
            InitializeComponent();

            WSClient = new TsgcWebSocketClient();
            WSClient.OnConnect += WSClientConnect;
            WSClient.OnMessage += WSClientMessage;
            WSClient.OnDisconnect += WSClientDisconnect;
            WSClient.OnError += WSClientError;
            WSClient.OnException += WSClientException;

            OKX = new TsgcWSAPI_OKX();
            OKX.OnConnect += OKXConnect;
            OKX.OnDisconnect += OKXDisconnect;
            OKX.OnOKXConnect += OKXOKXConnect;
            OKX.OnOKXError += OKXOKXError;
            OKX.OnOKXMessageChanged += OKXOKXMessage;
            OKX.OnOKXSubscribed += OKXOKXSubscribed;
            OKX.OnOKXUnSubscribed += OKXOKXUnsubscribed;
        }
```
