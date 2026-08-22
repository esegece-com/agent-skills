# TsgcWSAPI_HTX - Example

From the shipped demo `05.Crypto\20.HTX\HTX\FRMHTX.cs`, trimmed to the parts that touch
`TsgcWSAPI_HTX`. Open the demo for the whole program.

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

        TsgcWSAPI_HTX HTX;
        public FRMHTX()
        {
            InitializeComponent();

            WSClient = new TsgcWebSocketClient();
            WSClient.OnConnect += WSClientConnect;
            WSClient.OnMessage += WSClientMessage;
            WSClient.OnDisconnect += WSClientDisconnect;
            WSClient.OnError += WSClientError;
            WSClient.OnException += WSClientException;

            HTX = new TsgcWSAPI_HTX();
            HTX.OnHuobiSubscribed += HTXHuobiSubscribed;
            HTX.OnHuobiUnSubscribed += HTXHuobiUnSubscribed;
            HTX.OnHuobiUpdate += HTXHuobiUpdate;
            HTX.OnHuobiError += HTXHuobiError;

            HTXREST = new TsgcHTTP_API_HTX();
        }
```
