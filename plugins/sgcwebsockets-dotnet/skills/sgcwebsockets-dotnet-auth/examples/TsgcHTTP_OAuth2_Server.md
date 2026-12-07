# TsgcHTTP_OAuth2_Server - Example

From the shipped demo `20.HTTP_Protocol\02.OAuth2_Authentication\OAuth2Server\FRMOAuth2_server.cs`, trimmed to the parts that touch
`TsgcHTTP_OAuth2_Server`. Open the demo for the whole program.

```csharp
using System;
using System.Collections.Generic;
using System.ComponentModel;
using System.Data;
using System.Drawing;
using System.Linq;
using System.Text;
using System.Windows.Forms;
using System.Diagnostics;
using System.IO;
using esegece.sgcWebSockets;

        TsgcHTTP_OAuth2_Server oAuth2;
        public FRMOAuth2_server()
        {
            InitializeComponent();

            server = new TsgcWebSocketHTTPServer();
            server.OnStartup += OnStartupEvent;
            server.OnConnect += OnConnectEvent;
            server.OnMessage += OnMessageEvent;
            server.OnDisconnect += OnDisconnectEvent;
            server.OnException += OnExceptionEvent;
            server.OnError += OnErrorEvent;
            server.OnShutdown += OnShutdownEvent;
            server.OnCommandGet += OnCommandGetEvent;

            oAuth2 = new TsgcHTTP_OAuth2_Server();
            oAuth2.OnOAuth2Authentication += OnOAuth2AuthenticationEvent;
            oAuth2.OnOAuth2AfterRevokeToken += OnOAuth2AfterRevokeTokenEvent;
            oAuth2.OnOAuth2AfterIntrospectToken += OnOAuth2AfterIntrospectTokenEvent;
            oAuth2.OnOAuth2DeviceAuthorization += OnOAuth2DeviceAuthorizationEvent;
            oAuth2.OnOAuth2DeviceCodeVerification += OnOAuth2DeviceCodeVerificationEvent;
            oAuth2.OnOAuth2AfterRefreshToken += OnOAuth2AfterRefreshTokenEvent;

            // Enable new endpoints
            oAuth2.OAuth2Options.Revocation.Enabled = true;
            oAuth2.OAuth2Options.Introspection.Enabled = true;
            oAuth2.OAuth2Options.DeviceAuthorization.Enabled = true;

            // DPoP (RFC 9449)
            // oAuth2.OAuth2Options.DPoP = true;

            btnStart_Click(null, null);
        }

        private void btnStart_Click(object sender, EventArgs e)
        {
            server.Port = Int32.Parse(txtDefaultPort.Text);
            server.SSLOptions.Port = Int32.Parse(txtDefaultPort.Text);
            server.SSLOptions.CertFile = "sgc.pem";
            server.SSLOptions.KeyFile = "sgc.pem";
            server.SSLOptions.RootCertFile = "sgc.pem";
            server.SSLOptions.Version = TwsTLSVersions.tlsUndefined;
            server.SSLOptions.OpenSSL_Options.APIVersion = TwsOpenSSLAPI.oslAPI_1_0;

            // ... bindings
            // NOTE: server.Bindings string-assignment not available in the managed library (Bindings is TsgcWSBindings)
            // server.Bindings = txtHost.Text + ":" + txtDefaultPort.Text;

            server.SSL = true;

            // ... oauth2
            server.Authentication.Enabled = false;
            server.Authentication.OAuth.OAuth2 = null;
            if (chkOAuth2.Checked)
            {
                server.Authentication.Enabled = true;
                server.Authentication.OAuth.OAuth2 = oAuth2;

                // NOTE: AddApp is exposed on the Apps registry in the managed library (oAuth2.Apps.AddApp), not directly on TsgcHTTP_OAuth2_Server.
                oAuth2.Apps.AddApp(txtAppName.Text, txtRedirectURI.Text, txtClientId.Text, txtClientSecret.Text);
            }

            // ... active
            server.Active = true;
        }
```
