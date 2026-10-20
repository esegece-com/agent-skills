# TsgcChartDataSource_Binance - Example

From the shipped demo `Suite\Markets\MktBridge.cs`, trimmed to the parts that touch
`TsgcChartDataSource_Binance`. Open the demo for the whole program.

```csharp
using System;
using System.Windows.Forms;
using esegece.sgcCharts;
using esegece.sgcToolbar;
using esegece.sgcWebSockets;
using sgcUIDemo;

            private readonly TsgcChartDataSource_Binance FSource;
            public MktBinanceBridge()
            {
                FClient = new TsgcWebSocketClient();
                FClient.OnConnect += OnClientConnect;
                FClient.OnDisconnect += OnClientDisconnect;
                FClient.OnError += OnClientError;
                FAPI = new TsgcWSAPI_Binance();
                FAPI.Client = FClient;
                FSource = new TsgcChartDataSource_Binance();
                FSource.Active = false;
                FSource.API = FAPI;
                FSource.Symbol = CS_SYMBOL;
                FSource.Interval = TsgcWSBinanceChartIntervals.bci1m;
                FSource.Stream = TsgcChartBinanceStream.cbsKLine;
                FSource.ClosedOnly = false;
                FSource.Throttle = 100;
            }
```
