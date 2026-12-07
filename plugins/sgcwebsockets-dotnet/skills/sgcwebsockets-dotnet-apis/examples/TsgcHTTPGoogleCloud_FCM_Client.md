# TsgcHTTPGoogleCloud_FCM_Client - Example

From the shipped demo `20.HTTP_Protocol\03.Google\03.Google_FCM\GoogleFCM\FRMGoogleFCM.cs`, trimmed to the parts that touch
`TsgcHTTPGoogleCloud_FCM_Client`. Open the demo for the whole program.

```csharp
using System;
using System.Collections.Generic;
using System.ComponentModel;
using System.Data;
using System.Drawing;
using System.IO;
using System.Linq;
using System.Text;
using System.Windows.Forms;
using esegece.sgcWebSockets;

        TsgcHTTPGoogleCloud_FCM_Client GoogleFCM;
        public FRMGoogleFCM()
        {
            InitializeComponent();

            GoogleFCM = new TsgcHTTPGoogleCloud_FCM_Client();
            GoogleFCM.GoogleCloudOptions.Authentication = TsgcGoogleCloudAuthentication.gcaOAuth2;
            GoogleFCM.GoogleCloudOptions.JWT.Algorithm = TsgcHTTP_JWT_Algorithm.jwtRS256;
            GoogleFCM.GoogleCloudOptions.JWT.API_Endpoint = "https://FCM.googleapis.com/";
            GoogleFCM.GoogleCloudOptions.JWT.Expiry = 3600;
            GoogleFCM.GoogleCloudOptions.OAuth2.LocalIP = "127.0.0.1";
            GoogleFCM.GoogleCloudOptions.OAuth2.LocalPort = 8554;
            // NOTE: OAuth2.Scope is a List<string> in the managed library, not a TStrings.
            GoogleFCM.GoogleCloudOptions.OAuth2.Scope.Clear();
            GoogleFCM.GoogleCloudOptions.OAuth2.Scope.Add("https://www.googleapis.com/auth/FCM");
            GoogleFCM.LogFile.Enabled = false;

            DoFormCreate();
        }
```
