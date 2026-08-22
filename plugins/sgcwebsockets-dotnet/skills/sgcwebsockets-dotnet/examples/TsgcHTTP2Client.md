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
            http2Client.OnConnect += OnHTTP2ConnectEvent;
            http2Client.OnDisconnect += OnHTTP2DisconnectEvent;
            http2Client.OnResponse += OnHTTP2ResponseEvent;
            http2Client.OnException += OnHTTP2ExceptionEvent;
            http2Client.OnGoAway += OnHTTP2GoAwayEvent;

            cboMethod.SelectedIndex = 0;
            txtURL.Text = "https://httpbin.org/get";
        }

        private void OnHTTP2ConnectEvent(TsgcHTTP2Client Sender)
        {
            DoLog("Connected");
        }

        private void OnHTTP2DisconnectEvent(TsgcHTTP2Client Sender)
        {
            DoLog("Disconnected");
        }

        private void OnHTTP2ResponseEvent(TsgcHTTP2Client Sender, string Response)
        {
            DoLog("Async Response: " + Response);
        }

        private void OnHTTP2ExceptionEvent(TsgcHTTP2Client Sender, string Exception)
        {
            DoLog("Exception: " + Exception);
        }

        private void OnHTTP2GoAwayEvent(TsgcHTTP2Client Sender, string Error)
        {
            DoLog("GoAway: " + Error);
        }
```
