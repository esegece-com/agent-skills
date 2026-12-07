# TsgcHTTP_JWT_Client - Example

From the shipped demo `20.HTTP_Protocol\07.Apple_Push_Notifications\ApplePushNotifications\FRMApplePushNotifications.cs`, trimmed to the parts that touch
`TsgcHTTP_JWT_Client`. Open the demo for the whole program.

```csharp
using System;
using System.Collections.Generic;
using System.ComponentModel;
using System.Data;
using System.Drawing;
using System.IO;
using System.Linq;
using System.Text;
using System.Windows.Forms;
using esegece.sgcWebSockets;

        TsgcHTTP_JWT_Client sgcHTTP_JWT_Client1;
        public FRMApplePushNotifications()
        {
            InitializeComponent();

            sgcHTTP2Client1 = new TsgcHTTP2Client();
            sgcHTTP2Client1.NotifyEvents = TwsNotifyEvent.neAsynchronous;
            sgcHTTP2Client1.TLS = true;
            sgcHTTP2Client1.TLSOptions.VerifyCertificate = false;
            sgcHTTP2Client1.TLSOptions.Version = TwsTLSVersions.tls1_2;
            // NOTE: ALPNProtocols is a List<string> in the managed library, not a TStringList.
            sgcHTTP2Client1.TLSOptions.ALPNProtocols.Clear();
            sgcHTTP2Client1.TLSOptions.ALPNProtocols.Add("h2");
            sgcHTTP2Client1.OnHTTP2Exception += sgcHTTP2Client1HTTP2Exception;

            sgcHTTP_JWT_Client1 = new TsgcHTTP_JWT_Client();
        }
```
