# TsgcWSAPI_Kraken - Example

From the shipped demo `05.Crypto\08.Kraken\Kraken\FRMKraken.cs`, trimmed to the parts that touch
`TsgcWSAPI_Kraken`. Open the demo for the whole program.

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

        TsgcWSAPI_Kraken KRAKEN;
        TsgcWSAPI_Kraken_Futures KRAKEN_FUTURES;
        public FRMKraken()
        {
            InitializeComponent();

            WSClient = new TsgcWebSocketClient();
            WSClient.OnConnect += WSClientConnect;
            WSClient.OnMessage += WSClientMessage;
            WSClient.OnDisconnect += WSClientDisconnect;
            WSClient.OnError += WSClientError;
            WSClient.OnException += WSClientException;

            KRAKEN = new TsgcWSAPI_Kraken();
            KRAKEN.OnConnect += KRAKENConnect;
            KRAKEN.OnDisconnect += KRAKENDisconnect;
            KRAKEN.OnKrakenConnect += KRAKENKrakenConnect;
            KRAKEN.OnKrakenData += KRAKENKrakenData;
            KRAKEN.OnKrakenHTTPException += KRAKENKrakenHTTPException;
            KRAKEN.OnKrakenSubscribed += KRAKENKrakenSubscribed;
            KRAKEN.OnKrakenSubscriptionError += KRAKENKrakenSubscriptionError;
            KRAKEN.OnKrakenSystemStatus += KRAKENKrakenSystemStatus;
            KRAKEN.OnKrakenUnSubscribed += KRAKENKrakenUnSubscribed;

            KRAKEN_FUTURES = new TsgcWSAPI_Kraken_Futures();
            KRAKEN_FUTURES.OnConnect += KRAKEN_FUTURESConnect;
            KRAKEN_FUTURES.OnDisconnect += KRAKEN_FUTURESDisconnect;
            KRAKEN_FUTURES.OnKrakenData += KRAKEN_FUTURESKrakenData;
            KRAKEN_FUTURES.OnKrakenFuturesConnect += KRAKEN_FUTURESKrakenFuturesConnect;
            KRAKEN_FUTURES.OnKrakenFuturesError += KRAKEN_FUTURESKrakenFuturesError;
            KRAKEN_FUTURES.OnKrakenFuturesSubscribed += KRAKEN_FUTURESKrakenFuturesSubscribed;
            KRAKEN_FUTURES.OnKrakenFuturesUnSubscribed += KRAKEN_FUTURESKrakenFuturesUnSubscribed;
            KRAKEN_FUTURES.OnKrakenHTTPException += KRAKEN_FUTURESKrakenHTTPException;
        }
```
