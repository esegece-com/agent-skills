# TsgcHTTP_JWT_Server - Example

From the shipped demo `20.HTTP_Protocol\05.JWT\ServerJWT\FRMServerJWT.cs`, trimmed to the parts that touch
`TsgcHTTP_JWT_Server`. Open the demo for the whole program.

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

        TsgcHTTP_JWT_Server server_JWT;
        public FRMServerJWT()
        {
            InitializeComponent();

            server = new TsgcWebSocketHTTPServer();
            server.NotifyEvents = TwsNotifyEvent.neAsynchronous;
            server.Authentication.Enabled = true;
            server.OnStartup += OnStartupEvent;
            server.OnShutdown += OnShutdownEvent;
            server.OnCommandGet += OnCommandGetEvent;
            server.OnConnect += OnConnectEvent;

            server_JWT = new TsgcHTTP_JWT_Server();
            server_JWT.JWTOptions.Algorithms.ES.PublicKey =
                "-----BEGIN PUBLIC KEY-----" + Environment.NewLine +
                "MFkwEwYHKoZIzj0CAQYIKoZIzj0DAQcDQgAEEVs/o5+uQbTjL3chynL4wXgUg2R9" + Environment.NewLine +
                "q9UU8I5mEovUf86QZ7kOBIjJwqnzD1omageEHWwHdBO6B+dFabmdT9POxg==" + Environment.NewLine +
                "-----END PUBLIC KEY-----";
            server_JWT.JWTOptions.Algorithms.HS.Secret = "your-256-bit-secret";
            server_JWT.JWTOptions.Algorithms.RS.PublicKey =
                "-----BEGIN PUBLIC KEY-----" + Environment.NewLine +
                "MIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8AMIIBCgKCAQEAnzyis1ZjfNB0bBgKFMSv" + Environment.NewLine +
                "vkTtwlvBsaJq7S5wA+kzeVOVpVWwkWdVha4s38XM/pa/yr47av7+z3VTmvDRyAHc" + Environment.NewLine +
                "aT92whREFpLv9cj5lTeJSibyr/Mrm/YtjCZVWgaOYIhwrXwKLqPr/11inWsAkfIy" + Environment.NewLine +
                "tvHWTxZYEcXLgAXFuUuaS3uF9gEiNQwzGTU1v0FqkqTBr4B8nW3HCN47XUu0t8Y0" + Environment.NewLine +
                "e+lf4s4OxQawWD79J9/5d3Ry0vbV3Am1FtGJiJvOwRsIfVChDpYStTcHTCMqtvWb" + Environment.NewLine +
                "V6L11BWkpzGXSW4Hv43qa+GSYOD2QU68Mb59oSk2OB+BtOLpJofmbGEGgvmwyCI9" + Environment.NewLine +
                "MwIDAQAB" + Environment.NewLine +
                "-----END PUBLIC KEY-----";
            server.Authentication.JWT.JWT = server_JWT;

            server_JWT.OnJWTAfterValidateToken += OnJWTAfterValidateTokenEvent;
            server_JWT.OnJWTException += OnJWTException;

            btnStart_Click(null, null);
        }

        private void OnJWTAfterValidateTokenEvent(TsgcHTTP_JWT_Server Sender, TsgcWSConnection Connection, string aToken, string aHeader, string aPayload, string aError, ref bool Valid)
        {
            if (Valid == true)
            {
                DoLog("#Valid JWT: " + aHeader + " " + aPayload);
            }
            else
            {
                DoLog("#Invalid JWT: " + aError);
            }
        }

        private void OnJWTException(TsgcHTTP_JWT_Server Sender, TsgcWSConnection Connection, string Exception)
        {
            DoLog("#exception: " + Exception);
        }
```
