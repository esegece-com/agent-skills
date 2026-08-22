# TsgcWSAPI_Bybit - Example

From the shipped demo `05.Crypto\14.Bybit\Bybit\FRMBybit.cs`, trimmed to the parts that touch
`TsgcWSAPI_Bybit`. Open the demo for the whole program.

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

        TsgcWSAPI_Bybit Bybit;
        public FRMBybit()
        {
            InitializeComponent();

            WSClient = new TsgcWebSocketClient();
            WSClient.OnConnect += WSClientConnect;
            WSClient.OnMessage += WSClientMessage;
            WSClient.OnDisconnect += WSClientDisconnect;
            WSClient.OnError += WSClientError;
            WSClient.OnException += WSClientException;

            Bybit = new TsgcWSAPI_Bybit();
            Bybit.OnConnect += BybitConnect;
            Bybit.OnDisconnect += BybitDisconnect;
            Bybit.OnBybitAuthentication += BybitBybitAuthentication;
            Bybit.OnBybitSubscribe += BybitBybitSubscribe;
            Bybit.OnBybitUnSubscribe += BybitBybitUnSubscribe;
            Bybit.OnBybitData += BybitBybitData;
            Bybit.OnBybitError += BybitBybitError;
        }
```
