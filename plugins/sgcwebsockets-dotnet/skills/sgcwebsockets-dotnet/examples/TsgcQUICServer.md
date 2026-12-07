# TsgcQUICServer - Example

From the shipped demo `22.QUIC_Protocol\02.QUIC_Server\QUICServer\FRMQUICServer.cs`, trimmed to the parts that touch
`TsgcQUICServer`. Open the demo for the whole program.

```csharp
using System;
using System.Text;
using System.Windows.Forms;
using esegece.sgcWebSockets;

        private readonly TsgcQUICServer FServer;
        public FRMQUICServer()
        {
            InitializeComponent();

            FServer = new TsgcQUICServer();
            FServer.OnQUICConnect += OnQUICConnectEvent;
            FServer.OnQUICDisconnect += OnQUICDisconnectEvent;
            FServer.OnQUICData += OnQUICDataEvent;
            FServer.OnQUICException += OnQUICExceptionEvent;
            FServer.OnStartup += OnStartupEvent;
            FServer.OnShutdown += OnShutdownEvent;

            // Mirror the Delphi FormCreate defaults.
            txtHost.Text = "0.0.0.0";
            txtPort.Text = "4433";
            txtCertFile.Text = "server.crt";
            txtKeyFile.Text = "server.key";

            DoLog("QUIC Server Ready (managed System.Net.Quic / MsQuic transport)");
            DoLog("Note: Generate a self-signed cert with:");
            DoLog("  openssl req -x509 -newkey rsa:2048 -keyout server.key" +
                " -out server.crt -days 365 -nodes");
        }

        private void btnSend_Click(object sender, EventArgs e)
        {
            int vIdx = lstConnections.SelectedIndex;
            if (vIdx < 0)
            {
                DoLog("Select a connection first");
                return;
            }

            ConnectionItem vItem = lstConnections.Items[vIdx] as ConnectionItem;
            TsgcQUICServerConnection oConn = vItem != null ? vItem.Connection : null;
            if (oConn != null && oConn.Connected)
            {
                FServer.WriteData(oConn, Encoding.UTF8.GetBytes(txtSendData.Text));
                DoLog("Sent to " + oConn.PeerIP + ": " + txtSendData.Text);
            }
        }

        private void OnQUICConnectEvent(object Sender, TsgcQUICServerConnection aConnection)
        {
            DoLog("Client connected: " + aConnection.PeerIP + ":" + aConnection.PeerPort.ToString());
            UpdateConnectionList();
        }

        private void OnQUICDisconnectEvent(object Sender, TsgcQUICServerConnection aConnection,
            long aCode, string aReason)
        {
            DoLog("Client disconnected: " + aConnection.PeerIP + " (code=" + aCode.ToString() + ")");
            UpdateConnectionList();
        }

        private void OnQUICDataEvent(object Sender, TsgcQUICServerConnection aConnection, byte[] aData)
        {
            DoLog("Data from " + aConnection.PeerIP + ": " + Encoding.UTF8.GetString(aData) +
                " (" + aData.Length.ToString() + " bytes)");
        }

        private void OnQUICExceptionEvent(object Sender, TsgcQUICServerConnection aConnection, Exception aException)
        {
            DoLog("Exception: " + aException.Message);
        }

        private void UpdateConnectionList()
        {
            if (lstConnections.InvokeRequired)
            {
                lstConnections.Invoke(new Action(UpdateConnectionList));
                return;
            }

            lstConnections.Items.Clear();
            foreach (TsgcQUICServerConnection oConn in FServer.Connections)
            {
                if (oConn.Connected)
                {
                    lstConnections.Items.Add(new ConnectionItem(oConn));
                }
            }
        }

            public ConnectionItem(TsgcQUICServerConnection aConnection)
            {
                Connection = aConnection;
            }
```
