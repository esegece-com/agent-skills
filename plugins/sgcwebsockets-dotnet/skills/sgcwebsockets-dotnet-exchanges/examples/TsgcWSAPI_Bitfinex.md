# TsgcWSAPI_Bitfinex - Example

From the shipped demo `05.Crypto\21.Bitfinex\Bitfinex\FRMBitfinex.cs`, trimmed to the parts that touch
`TsgcWSAPI_Bitfinex`. Open the demo for the whole program.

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

        TsgcWSAPI_Bitfinex BITFINEX;
        public FRMBitfinex()
        {
            InitializeComponent();

            WSClient = new TsgcWebSocketClient();
            WSClient.OnConnect += WSClientConnect;
            WSClient.OnMessage += WSClientMessage;
            WSClient.OnDisconnect += WSClientDisconnect;
            WSClient.OnError += WSClientError;
            WSClient.OnException += WSClientException;

            BITFINEX = new TsgcWSAPI_Bitfinex();
            BITFINEX.OnConnect += BITFINEXConnect;
            BITFINEX.OnDisconnect += BITFINEXDisconnect;
            BITFINEX.OnMessage += BITFINEXMessage;
            BITFINEX.OnBitfinexConnect += BITFINEXBitfinexConnect;
            BITFINEX.OnBitfinexAuth += BITFINEXBitfinexAuth;
            BITFINEX.OnBitfinexUnauth += BITFINEXBitfinexUnauth;
            BITFINEX.OnBitfinexInfoMsg += BITFINEXBitfinexInfoMsg;
            BITFINEX.OnBitfinexSubscribed += BITFINEXBitfinexSubscribed;
            BITFINEX.OnBitfinexUnSubscribed += BITFINEXBitfinexUnSubscribed;
            BITFINEX.OnBitfinexUpdate += BITFINEXBitfinexUpdate;
            BITFINEX.OnBitfinexError += BITFINEXBitfinexError;
        }

        private void btnConfigDecStrings_Click(object sender, EventArgs e)
        {
            BITFINEX.Configuration(TsgcWSAPI_Bitfinex.CS_DEC_S);
        }

        private void btnConfigTimeStrings_Click(object sender, EventArgs e)
        {
            BITFINEX.Configuration(TsgcWSAPI_Bitfinex.CS_TIME_S);
        }

        private void btnConfigSequencing_Click(object sender, EventArgs e)
        {
            BITFINEX.Configuration(TsgcWSAPI_Bitfinex.CS_SEQ_ALL);
        }

        private void btnConfigChecksum_Click(object sender, EventArgs e)
        {
            BITFINEX.Configuration(TsgcWSAPI_Bitfinex.CHECKSUM);
        }
```
