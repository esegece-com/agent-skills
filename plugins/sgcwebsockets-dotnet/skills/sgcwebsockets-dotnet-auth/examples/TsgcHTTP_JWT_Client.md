# TsgcHTTP_JWT_Client - Example

From the shipped demo `20.HTTP_Protocol\05.JWT\ClientJWT\FRMClientJWT.cs`, trimmed to the parts that touch
`TsgcHTTP_JWT_Client`. Open the demo for the whole program.

```csharp
using System;
using System.Collections.Generic;
using System.ComponentModel;
using System.Data;
using System.Drawing;
using System.Linq;
using System.Text;
using System.Windows.Forms;
using System.IO;
using esegece.sgcWebSockets;

        TsgcHTTP_JWT_Client client_JWT;
        public FRMClientJWT()
        {
            InitializeComponent();

            client = new TsgcWebSocketClient();
            client.NotifyEvents = TwsNotifyEvent.neAsynchronous;
            client_JWT = new TsgcHTTP_JWT_Client();
            client.Authentication.Enabled = true;
            client.Authentication.Token.Enabled = true;
            client.Authentication.Session.Enabled = false;
            client.Authentication.Token.JWT = client_JWT;

            client.OnConnect += OnConnectEvent;
            client.OnDisconnect += OnDisconnectEvent;
            client.OnException += OnExceptionEvent;
            client.OnError += OnErrorEvent;
            client.OnMessage += OnMessageEvent;

            cboAlgorithm.SelectedIndex = 3;

            timeExpiration.Value = timeExpiration.Value.AddMinutes(10);
        }
```
