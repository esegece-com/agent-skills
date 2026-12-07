# TsgcQUICClient - Example

From the shipped demo `22.QUIC_Protocol\01.QUIC_Client\QUICClient\FRMQUICClient.cs`, trimmed to the parts that touch
`TsgcQUICClient`. Open the demo for the whole program.

```csharp
using System;
using System.Text;
using System.Windows.Forms;
using esegece.sgcWebSockets;

        private readonly TsgcQUICClient FClient;
        public FRMQUICClient()
        {
            InitializeComponent();

            FClient = new TsgcQUICClient();
            FClient.OnQUICConnect += OnQUICConnectEvent;
            FClient.OnQUICDisconnect += OnQUICDisconnectEvent;
            FClient.OnQUICException += OnQUICExceptionEvent;

            // Mirror the Delphi FormCreate defaults.
            FClient.SSLQUICOptions.VerifyCertificate = false;
            FClient.SSLQUICOptions.ConnectTimeout = 10000;

            txtHost.Text = "www.google.com";
            txtPort.Text = "443";

            DoLog("QUIC Client ready (managed System.Net.Quic / MsQuic transport)");
        }

        private void OnQUICConnectEvent(object Sender, TsgcQUICClientConnection aConnection)
        {
            DoLog("Connected (destination id=" +
                (aConnection != null ? aConnection.DestinationConnectionId.ToString() : "?") + ")");
            SetStatus("Status: Connected");
        }

        private void OnQUICDisconnectEvent(object Sender, TsgcQUICClientConnection aConnection,
            long aCode, string aReason)
        {
            DoLog("Disconnected (code=" + aCode.ToString() + ") " + aReason);
            SetStatus("Status: Disconnected");
        }

        private void OnQUICExceptionEvent(object Sender, TsgcQUICClientConnection aConnection, Exception E)
        {
            DoLog("#exception: " + E.Message);
            SetStatus("Status: Error");
        }
```
