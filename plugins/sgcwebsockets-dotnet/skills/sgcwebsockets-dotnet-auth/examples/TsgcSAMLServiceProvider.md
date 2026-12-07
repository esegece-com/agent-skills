# TsgcSAMLServiceProvider - Example

From the shipped demo `26.Authentication\03.SAML_ServiceProvider\SAML_SP\FRMSAML_SP.cs`, trimmed to the parts that touch
`TsgcSAMLServiceProvider`. Open the demo for the whole program.

```csharp
using System;
using System.Collections.Generic;
using System.Diagnostics;
using System.IO;
using System.Windows.Forms;
using esegece.sgcWebSockets;

        TsgcSAMLServiceProvider SAML;
        public FRMSAML_SP()
        {
            InitializeComponent();

            Server = new TsgcWebSocketHTTPServer();
            Server.OnStartup += ServerStartup;
            Server.OnShutdown += ServerShutdown;
            Server.OnCommandGet += ServerCommandGet;

            SAML = new TsgcSAMLServiceProvider();
            SAML.OnSAMLError += SAMLSAMLError;
        }

        private void ServerCommandGet(TsgcWSConnection aConnection, TsgcWSHTTPRequestInfo aRequestInfo,
            TsgcWSHTTPResponseInfo aResponseInfo)
        {
            try
            {
                if (aRequestInfo.Document == "/metadata")
                {
                    // ... service provider metadata, import it in the identity provider
                    aResponseInfo.ContentText = SAML.GetMetadata();
                    aResponseInfo.ContentType = "application/xml; charset=utf-8";
                    aResponseInfo.ResponseNo = 200;
                }
                else if (aRequestInfo.Document == "/login")
                    DoLogin(aResponseInfo);
                else if (aRequestInfo.Document == "/acs")
                    DoACS(aRequestInfo, aResponseInfo);
                else if (aRequestInfo.Document == "/" || aRequestInfo.Document == "/index.html")
                    DoPage(aResponseInfo, "<h1>SAML Service Provider</h1>" +
                        "<p>sgcWebSockets .NET TsgcSAMLServiceProvider, sgcAuth demo</p>" +
                        "<p><a href=\"/login\">Sign in with the identity provider</a></p>" +
                        "<p><a href=\"/metadata\">Service provider metadata</a></p>");
                else
                    aResponseInfo.ResponseNo = 404;
            }
            catch (Exception E)
            {
                DoLog("#error " + aRequestInfo.Document + ": " + E.Message);
                DoPage(aResponseInfo, "<h1 class=\"err\">Error</h1><p>" + HTMLEncode(E.Message) + "</p>");
                aResponseInfo.ResponseNo = 500;
            }
        }
```
