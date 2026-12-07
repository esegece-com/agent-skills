# TsgcMailOAuth2 - Example

From the shipped demo `26.Authentication\06.Mail_OAuth2\MailOAuth2\FRMMailOAuth2.cs`, trimmed to the parts that touch
`TsgcMailOAuth2`. Open the demo for the whole program.

```csharp
using System;
using System.Collections.Generic;
using System.Globalization;
using System.IO;
using System.Net.Security;
using System.Net.Sockets;
using System.Security.Authentication;
using System.Security.Cryptography.X509Certificates;
using System.Text;
using System.Threading;
using System.Windows.Forms;
using esegece.sgcWebSockets;

        TsgcMailOAuth2 Mail;
        public FRMMailOAuth2()
        {
            InitializeComponent();

            Mail = new TsgcMailOAuth2();
            Mail.OnTokensChanged += MailTokensChanged;
            Mail.OnDeviceCode += MailDeviceCode;
            Mail.OnError += MailError;
        }

        static string GetSMTPHost(int aProvider)
        {
            return aProvider == (int)TsgcMailOAuth2Provider.mopGmail ? "smtp.gmail.com" : "smtp.office365.com";
        }

        static string GetIMAPHost(int aProvider)
        {
            return aProvider == (int)TsgcMailOAuth2Provider.mopGmail ? "imap.gmail.com" : "outlook.office365.com";
        }

        private void DoConfigure()
        {
            Mail.Provider = (TsgcMailOAuth2Provider)cboProvider.SelectedIndex;
            Mail.Flow = (TsgcMailOAuth2Flow)cboFlow.SelectedIndex;
            Mail.TenantId = txtTenantId.Text.Trim();
            Mail.ClientId = txtClientId.Text.Trim();
            Mail.ClientSecret = txtClientSecret.Text.Trim();
            // ... the scopes follow the protocols
            TsgcMailOAuth2Protocols vProtocols = TsgcMailOAuth2Protocols.None;
            if (chkSMTP.Checked)
                vProtocols |= TsgcMailOAuth2Protocols.mpSMTP;
            if (chkIMAP.Checked)
                vProtocols |= TsgcMailOAuth2Protocols.mpIMAP;
            if (chkPOP3.Checked)
                vProtocols |= TsgcMailOAuth2Protocols.mpPOP3;
            Mail.Protocols = vProtocols;
            // ... loopback server of the authorization code flow: Entra ID accepts
            // ... http://localhost on any port, Google http://127.0.0.1
            int vPort;
            if (!int.TryParse(txtPort.Text.Trim(), out vPort))
                vPort = 8080;
            Mail.LocalServerOptions.IP = "127.0.0.1";
            Mail.LocalServerOptions.Port = vPort;
            if (Mail.Provider == TsgcMailOAuth2Provider.mopGmail)
                Mail.LocalServerOptions.RedirectURL = "http://127.0.0.1:" + vPort.ToString();
            else
                Mail.LocalServerOptions.RedirectURL = "http://localhost:" + vPort.ToString();
            // ... the token requests use the managed TLS client, the certificates
            // ... are verified with the Windows trust store
        }

        private void btnSignInClick(object sender, EventArgs e)
        {
            DoConfigure();
            if (Mail.ClientId == "")
            {
                MessageBox.Show("Register an application with the provider and type its " +
                    "Client Id (see readme.html).");
                return;
            }
            txtDeviceCode.Text = "";
            txtVerificationURI.Text = "";
            try
            {
                // ... browser + loopback server, or device code + polling
                Mail.Stop();
                Mail.Start();
                if (Mail.Flow == TsgcMailOAuth2Flow.mofDeviceCode)
                    DoLog("#device code requested, follow the instructions below");
                else
                    DoLog("#sign in and accept the consent screen in the browser");
            }
            catch (Exception E)
            {
                DoLog("#sign in error: " + E.Message);
            }
        }
```
