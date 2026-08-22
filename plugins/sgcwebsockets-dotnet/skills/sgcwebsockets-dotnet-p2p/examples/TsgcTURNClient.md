# TsgcTURNClient - Example

From the shipped demo `35.P2P\03.TURN\ClientTURN\FRMClientTURN.cs`, trimmed to the parts that touch
`TsgcTURNClient`. Open the demo for the whole program.

```csharp
using System;
using System.Collections.Generic;
using System.ComponentModel;
using System.Data;
using System.Drawing;
using System.Linq;
using System.Text;
using System.Windows.Forms;
using esegece.sgcWebSockets;

        TsgcTURNClient turn_client;
        public FRMClientTURN()
        {
            InitializeComponent();

            cboTransport.SelectedIndex = 0;

            turn_client = new TsgcTURNClient();
            turn_client.NotifyEvents = TwsNotifyEvent.neAsynchronous;
            turn_client.OnSTUNException += OnSTUNExceptionEvent;
            turn_client.OnSTUNResponseSuccess += OnSTUNResponseSuccessEvent;
            turn_client.OnSTUNResponseError += OnSTUNResponseErrorEvent;

            turn_client.OnTURNAllocate += OnTURNAllocateEvent;
            turn_client.OnTURNRefresh += OnTURNRefreshEvent;
            turn_client.OnTURNCreatePermission += OnTURNCreatePermissionEvent;
            turn_client.OnTURNDataIndication += OnTURNDataIndicationEvent;
            turn_client.OnTURNChannelBind += OnTURNChannelBindEvent;
            turn_client.OnTURNChannelData += OnTURNChannelDataEvent;
        }
```
