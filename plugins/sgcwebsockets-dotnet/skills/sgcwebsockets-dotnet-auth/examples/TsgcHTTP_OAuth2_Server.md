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

        private void OnOAuth2AfterRevokeTokenEvent(TsgcHTTP_OAuth2_Server Sender, TsgcWSConnection Connection, string Token, string TokenTypeHint, ref bool Revoked)
        {
            Revoked = true;
            DoLog("#revoke token: " + Token + " (" + TokenTypeHint + ")");
        }

        private void OnOAuth2AfterIntrospectTokenEvent(TsgcHTTP_OAuth2_Server Sender, TsgcWSConnection Connection, TsgcHTTPOAuth2Request OAuth2, string Token, ref bool IsActive)
        {
            IsActive = true;
            DoLog("#introspect token: " + Token + " active=" + IsActive.ToString());
        }

        private void OnOAuth2DeviceAuthorizationEvent(TsgcHTTP_OAuth2_Server Sender, TsgcWSConnection Connection, string ClientId, string Scope, ref bool Authorized)
        {
            Authorized = true;
            DoLog("#device authorization: ClientId=" + ClientId + " Scope=" + Scope);
        }

        private void OnOAuth2DeviceCodeVerificationEvent(TsgcHTTP_OAuth2_Server Sender, TsgcWSConnection Connection, string UserCode, ref bool Authenticated)
        {
            Authenticated = true;
            DoLog("#device code verification: UserCode=" + UserCode);
        }

        private void OnOAuth2AfterRefreshTokenEvent(TsgcHTTP_OAuth2_Server Sender, TsgcWSConnection Connection, TsgcHTTPOAuth2Request OAuth2, string Response)
        {
            DoLog("#refresh token: token refreshed");
        }
```
