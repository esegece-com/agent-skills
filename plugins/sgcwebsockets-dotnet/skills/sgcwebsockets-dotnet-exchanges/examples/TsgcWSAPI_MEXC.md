# TsgcWSAPI_MEXC - Example

From the shipped demo `05.Crypto\15.MEXC\MEXC\FRMMEXC.cs`, trimmed to the parts that touch
`TsgcWSAPI_MEXC`. Open the demo for the whole program.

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

        TsgcWSAPI_MEXC MEXC;
        TsgcWSAPI_MEXC_Futures MEXCFUT;
        public FRMMEXC()
        {
            InitializeComponent();

            WSClient = new TsgcWebSocketClient();
            WSClient.OnConnect += WSClientConnect;
            WSClient.OnMessage += WSClientMessage;
            WSClient.OnDisconnect += WSClientDisconnect;
            WSClient.OnError += WSClientError;
            WSClient.OnException += WSClientException;

            MEXC = new TsgcWSAPI_MEXC();
            MEXC.OnConnect += MEXCConnect;
            MEXC.OnDisconnect += MEXCDisconnect;
            MEXC.OnMEXCResponse += MEXCMEXCResponse;
            MEXC.OnMEXCMarketStream += MEXCMEXCMarketStream;
            MEXC.OnMEXCUserDataStream += MEXCMEXCUserDataStream;
            MEXC.OnMEXCException += MEXCMEXCException;

            MEXCFUT = new TsgcWSAPI_MEXC_Futures();
            MEXCFUT.OnConnect += MEXCFUTConnect;
            MEXCFUT.OnDisconnect += MEXCFUTDisconnect;
            MEXCFUT.OnMEXCLogin += MEXCFUTMEXCLogin;
            MEXCFUT.OnMEXCSubscribed += MEXCFUTMEXCSubscribed;
            MEXCFUT.OnMEXCUnsubscribed += MEXCFUTMEXCUnsubscribed;
            MEXCFUT.OnMEXCMessage += MEXCFUTMEXCMessage;
            MEXCFUT.OnMEXCError += MEXCFUTMEXCError;
        }
```
