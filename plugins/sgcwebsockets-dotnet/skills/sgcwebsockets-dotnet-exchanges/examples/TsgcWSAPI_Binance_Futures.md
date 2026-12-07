# TsgcWSAPI_Binance_Futures - Example

From the shipped demo `02.WebSocket_Protocols\09.Binance_Trade_Futures\BinanceFutures\FRMBinanceFutures.cs`, trimmed to the parts that touch
`TsgcWSAPI_Binance_Futures`. Open the demo for the whole program.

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

        private TsgcWSAPI_Binance_Futures BinanceFut;
        public FRMBinanceFutures()
        {
            InitializeComponent();

            WSClient = new TsgcWebSocketClient();
            WSClient.Host = "dstream.binance.com";
            WSClient.Port = 443;
            WSClient.TLS = true;
            WSClient.Options.Parameters = "/ws";

            BinanceFut = new TsgcWSAPI_Binance_Futures();
            BinanceFut.FuturesContracts = TsgcWSBinanceFuturesContracts.bfcCOIN;
            BinanceFut.Client = WSClient;

            WSClient.OnConnect += wsclientConnect;
            WSClient.OnMessage += wsclientMessage;
            WSClient.OnDisconnect += wsclientDisconnect;
            WSClient.OnException += wsclientException;
            BinanceFut.OnBinanceHTTPException += binancefutBinanceHTTPException;

            btnNewOrder.Click += btnNewOrderClick;
            btnAllOrders.Click += btnAllOrdersClick;
            btnCancelAllOpenOrders.Click += btnCancelAllOpenOrdersClick;
            btnSubscribeTicker.Click += btnSubscribeTickerClick;
            btnTickerSnapshot.Click += btnTickerSnapshotClick;

            cboSide.Items.AddRange(new object[] { "BUY", "SELL" });
            cboSide.SelectedIndex = 0;
            cboOrderType.Items.AddRange(new object[] { "MARKET", "LIMIT" });
            cboOrderType.SelectedIndex = 1;

            WSClient.Active = false;
        }
```
