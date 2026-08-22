# TsgcSTUNClient - Example

From the shipped demo `35.P2P\02.STUN\ClientSTUN\FRMClientSTUN.cs`, trimmed to the parts that touch
`TsgcSTUNClient`. Open the demo for the whole program.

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

        TsgcSTUNClient stun_client;
        public FRMClientSTUN()
        {
            InitializeComponent();

            cboTransport.SelectedIndex = 0;

            stun_client = new TsgcSTUNClient();
            stun_client.NotifyEvents = TwsNotifyEvent.neAsynchronous;
            stun_client.OnSTUNException += OnSTUNExceptionEvent;
            stun_client.OnSTUNResponseSuccess += OnSTUNResponseSuccessEvent;
            stun_client.OnSTUNResponseError += OnSTUNResponseErrorEvent;
        }
```
