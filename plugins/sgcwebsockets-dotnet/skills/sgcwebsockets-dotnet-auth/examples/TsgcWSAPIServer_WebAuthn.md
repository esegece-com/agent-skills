# TsgcWSAPIServer_WebAuthn - Example

From the shipped demo `26.Authentication\01.Passkeys\Passkeys\FRMPasskeys.cs`, trimmed to the parts that touch
`TsgcWSAPIServer_WebAuthn`. Open the demo for the whole program.

```csharp
using System;
using System.Collections.Generic;
using System.Diagnostics;
using System.IO;
using System.Text.Json;
using System.Windows.Forms;
using esegece.sgcWebSockets;

        TsgcWSAPIServer_WebAuthn WebAuthn;
        public FRMPasskeys()
        {
            InitializeComponent();

            Server = new TsgcWebSocketHTTPServer();
            Server.OnStartup += ServerStartup;
            Server.OnShutdown += ServerShutdown;
            Server.OnCommandGet += ServerCommandGet;

            WebAuthn = new TsgcWSAPIServer_WebAuthn();
            WebAuthn.Server = Server;
            WebAuthn.OnWebAuthnRegistrationSuccessful += WebAuthnWebAuthnRegistrationSuccessful;
            WebAuthn.OnWebAuthnRegistrationError += WebAuthnWebAuthnRegistrationError;
            WebAuthn.OnWebAuthnAuthenticationOptionsRequest += WebAuthnWebAuthnAuthenticationOptionsRequest;
            WebAuthn.OnWebAuthnAuthenticationGetCredential += WebAuthnWebAuthnAuthenticationGetCredential;
            WebAuthn.OnWebAuthnAuthenticationSuccessfulEx += WebAuthnWebAuthnAuthenticationSuccessful;
            WebAuthn.OnWebAuthnAuthenticationError += WebAuthnWebAuthnAuthenticationError;
            WebAuthn.OnWebAuthnException += WebAuthnWebAuthnException;
        }
```
