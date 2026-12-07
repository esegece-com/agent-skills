# TsgcHTTP_OAuth2_Client - Example

From the shipped demo `20.HTTP_Protocol\02.OAuth2_Authentication\OAuth2_client\FRMOAuth2_client.cs`, trimmed to the parts that touch
`TsgcHTTP_OAuth2_Client`. Open the demo for the whole program.

```csharp
using System;
using System.Collections.Generic;
using System.ComponentModel;
using System.Data;
using System.Drawing;
using System.Linq;
using System.Text;
using System.Windows.Forms;
using esegece.sgcWebSockets;

        TsgcHTTP_OAuth2_Client oAuth2;
        public FRMOAuth2_client()
        {
            InitializeComponent();

            oAuth2 = new TsgcHTTP_OAuth2_Client();
            oAuth2.OnAfterAccessToken += OnAfterAccessTokenEvent;
            oAuth2.OnAfterAuthorizeCode += OnAfterAuthorizeCodeEvent;
            oAuth2.OnAfterRefreshToken += OnAfterRefreshTokenEvent;
            oAuth2.OnErrorAccessToken += OnErrorAccessTokenEvent;
            oAuth2.OnErrorAuthorizeCode += OnErrorAuthorizeCodeEvent;
            oAuth2.OnErrorRefreshToken += OnErrorRefreshTokenEvent;
            oAuth2.OnHTTPResponse += OnHTTPResponseEvent;
            oAuth2.OnException += OnExceptionEvent;
            oAuth2.OnBeforeAccessToken += OnBeforeAccessTokenEvent;
            oAuth2.OnBeforeRefreshToken += OnBeforeRefreshTokenEvent;
            oAuth2.OnBeforeRevokeToken += OnBeforeRevokeTokenEvent;
            oAuth2.OnAfterRevokeToken += OnAfterRevokeTokenEvent;
            oAuth2.OnBeforeIntrospectToken += OnBeforeIntrospectTokenEvent;
            oAuth2.OnAfterIntrospectToken += OnAfterIntrospectTokenEvent;
            oAuth2.OnDeviceCode += OnDeviceCodeEvent;
            oAuth2.OnDeviceCodeExpired += OnDeviceCodeExpiredEvent;

            cboConfiguration.SelectedIndex = 0;
        }
```
