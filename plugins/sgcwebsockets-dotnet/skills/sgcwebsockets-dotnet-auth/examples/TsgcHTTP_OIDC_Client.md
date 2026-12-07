# TsgcHTTP_OIDC_Client - Example

From the shipped demo `26.Authentication\04.OpenID_Connect\OIDC\FRMOIDC.cs`, trimmed to the parts that touch
`TsgcHTTP_OIDC_Client`. Open the demo for the whole program.

```csharp
using System;
using System.Collections.Generic;
using System.Text.Json;
using System.Windows.Forms;
using esegece.sgcWebSockets;

        TsgcHTTP_OIDC_Client OIDC;
        public FRMOIDC()
        {
            InitializeComponent();

            OIDC = new TsgcHTTP_OIDC_Client();
            OIDC.OnOIDCIDToken += OIDCOIDCIDToken;
            OIDC.OnAfterAccessToken += OIDCAfterAccessToken;
            OIDC.OnErrorAuthorizeCode += OIDCErrorAuthorizeCode;
            OIDC.OnErrorAccessToken += OIDCErrorAccessToken;
            OIDC.OnHTTPResponse += OIDCHTTPResponse;
        }
```
