# TsgcHTTP2Client - Example

From the shipped demo `20.HTTP_Protocol\01.HTTP2_Server_And_Client\HTTP2Client\FRMHTTP2_Client.cs`, trimmed to the parts that touch
`TsgcHTTP2Client`. Open the demo for the whole program.

```csharp
using System;
using System.Windows.Forms;
using esegece.sgcWebSockets;

        TsgcHTTP2Client http2Client;
        public FRMHTTP2_Client()
        {
            InitializeComponent();

            http2Client = new TsgcHTTP2Client();
            http2Client.OnHTTP2Connect += OnHTTP2ConnectEvent;
            http2Client.OnHTTP2Disconnect += OnHTTP2DisconnectEvent;
            http2Client.OnHTTP2Response += OnHTTP2ResponseEvent;
            http2Client.OnHTTP2Exception += OnHTTP2ExceptionEvent;
            http2Client.OnHTTP2GoAway += OnHTTP2GoAwayEvent;

            cboMethod.SelectedIndex = 0;
            txtURL.Text = "https://httpbin.org/get";
        }
```
