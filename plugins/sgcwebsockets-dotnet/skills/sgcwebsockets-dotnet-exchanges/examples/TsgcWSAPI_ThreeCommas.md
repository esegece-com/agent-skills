# TsgcWSAPI_ThreeCommas - Example

From the shipped demo `05.Crypto\10.ThreeCommas\ThreeCommas\FRMThreeCommas.cs`, trimmed to the parts that touch
`TsgcWSAPI_ThreeCommas`. Open the demo for the whole program.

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

        TsgcWSAPI_ThreeCommas THREE_COMMAS;
        public FRMThreeCommas()
        {
            InitializeComponent();

            WSClient = new TsgcWebSocketClient();
            WSClient.OnConnect += WSClientConnect;
            WSClient.OnMessage += WSClientMessage;
            WSClient.OnDisconnect += WSClientDisconnect;
            WSClient.OnError += WSClientError;
            WSClient.OnException += WSClientException;

            THREE_COMMAS = new TsgcWSAPI_ThreeCommas();
            THREE_COMMAS.OnConnect += THREE_COMMASConnect;
            THREE_COMMAS.OnDisconnect += THREE_COMMASDisconnect;
            THREE_COMMAS.OnThreeCommasConnect += THREE_COMMASThreeCommasConnect;
            THREE_COMMAS.OnThreeCommasConfirmSubscription += THREE_COMMASThreeCommasConfirmSubscription;
            THREE_COMMAS.OnThreeCommasRejectSubscription += THREE_COMMASThreeCommasRejectSubscription;
            THREE_COMMAS.OnThreeCommasMessage += THREE_COMMASThreeCommasMessage;
            THREE_COMMAS.OnThreeCommasPing += THREE_COMMASThreeCommasPing;
            THREE_COMMAS.OnThreeCommasHTTPException += THREE_COMMASThreeCommasHTTPException;
        }
```
