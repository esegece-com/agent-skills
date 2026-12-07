# TsgcTOTPAuthenticator - Example

From the shipped demo `26.Authentication\02.TOTP\TOTP\FRMTOTP.cs`, trimmed to the parts that touch
`TsgcTOTPAuthenticator`. Open the demo for the whole program.

```csharp
using System;
using System.Collections.Generic;
using System.Drawing;
using System.Windows.Forms;
using esegece.sgcWebSockets;

        TsgcTOTPAuthenticator TOTP;
        public FRMTOTP()
        {
            InitializeComponent();
            TOTP = new TsgcTOTPAuthenticator();
        }
```
