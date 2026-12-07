# TsgcHTTP3Client - Example

From the shipped demo `22.QUIC_Protocol\03.HTTP3_Client\HTTP3Client\FRMHTTP3Client.cs`, trimmed to the parts that touch
`TsgcHTTP3Client`. Open the demo for the whole program.

```csharp
using System;
using System.Collections.Generic;
using System.ComponentModel;
using System.Drawing;
using System.Globalization;
using System.Linq;
using System.Text;
using System.Windows.Forms;
using esegece.sgcWebSockets;

        private readonly TsgcHTTP3Client FClient;
        public FRMHTTP3Client()
        {
            InitializeComponent();

            FClient = new TsgcHTTP3Client();
            FClient.OnConnect += OnH3Connect;
            FClient.OnError += OnH3Error;
            FClient.OnResponse += OnH3Response;
            FClient.OnAltSvc += OnAltSvc;
            FClient.TLSOptions.VerifyCertificate = false;
            FClient.ConnectTimeout = 10000;
            FClient.ReadTimeout = 30000;
            FClient.UserAgent = "sgcWebSockets/HTTP3Client";

            // Mirror the Delphi FormCreate defaults.
            txtURL.Text = "https://www.google.com/";
            cboContentType.Items.Add("application/json");
            cboContentType.Items.Add("application/x-www-form-urlencoded");
            cboContentType.Items.Add("text/plain");
            cboContentType.SelectedIndex = 0;

            DoLog("HTTP/3 Client Ready");
        }
```
