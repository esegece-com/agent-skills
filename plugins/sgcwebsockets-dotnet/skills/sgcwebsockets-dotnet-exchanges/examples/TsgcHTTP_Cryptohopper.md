# TsgcHTTP_Cryptohopper - Example

From the shipped demo `50.Other\03.Cryptohopper\Cryptohopper\FRMCryptohopper.cs`, trimmed to the parts that touch
`TsgcHTTP_Cryptohopper`. Open the demo for the whole program.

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

        TsgcHTTP_Cryptohopper cryptohopper;
        public FRMCryptohopper()
        {
            InitializeComponent();

            cryptohopper = new TsgcHTTP_Cryptohopper();
            cryptohopper.OnWebhook += cryptohopperWebhook;
            cryptohopper.CryptohopperOptions.LogOptions.Enabled = false;
            cryptohopper.CryptohopperOptions.OAuth2.LocalIP = "127.0.0.1";
            cryptohopper.CryptohopperOptions.OAuth2.LocalPort = 8080;
            cryptohopper.CryptohopperOptions.OAuth2.Scope.Clear();
            cryptohopper.CryptohopperOptions.OAuth2.Scope.Add("read,notifications,manage,trade");
            cryptohopper.CryptohopperOptions.Webhook.Enabled = false;
            cryptohopper.CryptohopperOptions.Webhook.Host = "127.0.0.1";
            cryptohopper.CryptohopperOptions.Webhook.Port = 443;
            cryptohopper.CryptohopperOptions.Webhook.SSLOptions.VerifyCertificate = false;
            cryptohopper.CryptohopperOptions.Webhook.SSLOptions.VerifyDepth = 0;
            cryptohopper.CryptohopperOptions.Webhook.SSLOptions.Version = TwsTLSVersions.tls1_2;
            cryptohopper.CryptohopperOptions.Webhook.SSLOptions.Port = 443;
            cryptohopper.CryptohopperOptions.Webhook.ValidationCode = "1234";
        }

        private TsgcHTTP_Cryptohopper GetCryptohopper()
        {
            cryptohopper.CryptohopperOptions.OAuth2.ClientId = txtClientId.Text;
            cryptohopper.CryptohopperOptions.OAuth2.ClientSecret = txtClientSecret.Text;
            cryptohopper.CryptohopperOptions.OAuth2.LocalIP = txtLocalIP.Text;
            cryptohopper.CryptohopperOptions.OAuth2.LocalPort = int.Parse(txtLocalPort.Text);

            cryptohopper.CryptohopperOptions.Webhook.Enabled = chkWebhook.Checked;
            cryptohopper.CryptohopperOptions.Webhook.Host = txtHost.Text;
            cryptohopper.CryptohopperOptions.Webhook.Port = int.Parse(txtPort.Text);
            cryptohopper.CryptohopperOptions.Webhook.ValidationCode = txtValidationCode.Text;
            cryptohopper.CryptohopperOptions.Webhook.SSLOptions.CertFile = txtCertificate.Text;
            cryptohopper.CryptohopperOptions.Webhook.SSLOptions.KeyFile = txtCertificate.Text;
            cryptohopper.CryptohopperOptions.Webhook.SSLOptions.RootCertFile = txtCertificate.Text;
            cryptohopper.CryptohopperOptions.Webhook.SSLOptions.Password = txtPassword.Text;

            return cryptohopper;
        }
```
