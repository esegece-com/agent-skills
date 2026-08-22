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

        private void OnAfterAccessTokenEvent(TsgcHTTP_OAuth2_Client Sender, string Access_Token, string Token_Type, string Expires_In, string Refresh_Token, string Scope, string RawParams, ref bool Handled)
        {
            DoLog("After Access Token: " + RawParams);
            DoLog("  Token Type: " + Token_Type + " | Expires In: " + Expires_In + " | Scope: " + Scope);

            txtAccessToken.Text = Access_Token;
            txtTokenType.Text = Token_Type;
            txtExpiresIn.Text = Expires_In;
            txtRefreshToken.Text = Refresh_Token;
            txtScopes.Text = Scope;
        }

        private void OnAfterAuthorizeCodeEvent(TsgcHTTP_OAuth2_Client Sender, string Code, string State, string Scope, string RawParams, ref bool Handled)
        {
            DoLog("After Authorize Code: " + RawParams);
        }

        private void OnAfterRefreshTokenEvent(TsgcHTTP_OAuth2_Client Sender, string Access_Token, string Token_Type, string Expires_In, string Refresh_Token, string Scope, string RawParams, ref bool Handled)
        {
            DoLog("After Refresh Token: " + RawParams);
        }

        private void OnErrorAccessTokenEvent(TsgcHTTP_OAuth2_Client Sender, string Error, string Error_Description, string Error_URI, string RawParams)
        {
            DoLog("Error Access Token: " + Error + " " + Error_Description);
        }

        private void OnErrorAuthorizeCodeEvent(TsgcHTTP_OAuth2_Client Sender, string Error, string Error_Description, string Error_URI, string State, string RawParams)
        {
            DoLog("Error Authorize Code: " + Error + " " + Error_Description);
        }

        private void OnErrorRefreshTokenEvent(TsgcHTTP_OAuth2_Client Sender, string Error, string Error_Description, string Error_URI, string RawParams)
        {
            DoLog("Error Refresh Token: " + Error + " " + Error_Description);
        }

        private void OnHTTPResponseEvent(TsgcHTTP_OAuth2_Client Sender, ref int Code, ref string Text)
        {
            Code = 200;
            Text = "Successful Authorization";
        }

        private void OnExceptionEvent(TsgcHTTP_OAuth2_Client Sender, string Exception)
        {
            DoLog("Exception: " + Exception);
        }

        private void OnAfterRevokeTokenEvent(TsgcHTTP_OAuth2_Client Sender, string Token, string TokenTypeHint, string RawResponse)
        {
            DoLog("After Revoke Token (" + TokenTypeHint + "): " + RawResponse);

            if (TokenTypeHint == "access_token")
                txtAccessToken.Text = "";
            else if (TokenTypeHint == "refresh_token")
                txtRefreshToken.Text = "";
        }

        private void OnAfterIntrospectTokenEvent(TsgcHTTP_OAuth2_Client Sender, bool Active, string Scope, string ClientId, string Username, string TokenType, string RawResponse)
        {
            if (Active)
            {
                DoLog("Introspect Token: ACTIVE");
                DoLog("  Scope: " + Scope);
                DoLog("  ClientId: " + ClientId);
                DoLog("  Username: " + Username);
                DoLog("  TokenType: " + TokenType);
            }
            else
                DoLog("Introspect Token: INACTIVE");

            DoLog("  Raw Response: " + RawResponse);
        }

        private void OnDeviceCodeEvent(TsgcHTTP_OAuth2_Client Sender, string DeviceCode, string UserCode, string VerificationURI, string VerificationURIComplete, int ExpiresIn, int Interval)
        {
            DoLog("Device Code: " + DeviceCode);
            DoLog("User Code: " + UserCode);
            DoLog("Verification URI: " + VerificationURI);
            if (!string.IsNullOrEmpty(VerificationURIComplete))
                DoLog("Verification URI Complete: " + VerificationURIComplete);
            DoLog("Expires In: " + ExpiresIn.ToString() + "s | Interval: " + Interval.ToString() + "s");
        }

        private void OnDeviceCodeExpiredEvent(TsgcHTTP_OAuth2_Client Sender)
        {
            DoLog("Device Code Expired");
        }

        private void OnBeforeAccessTokenEvent(TsgcHTTP_OAuth2_Client Sender, ref string URL, ref string Parameters, ref bool Handled)
        {
            DoLog("Before Access Token: " + URL);
        }

        private void OnBeforeRefreshTokenEvent(TsgcHTTP_OAuth2_Client Sender, ref string URL, ref string Parameters, ref bool Handled)
        {
            DoLog("Before Refresh Token: " + URL);
        }

        private void OnBeforeRevokeTokenEvent(TsgcHTTP_OAuth2_Client Sender, ref string URL, ref string Parameters, ref bool Handled)
        {
            DoLog("Before Revoke Token: " + URL);
        }

        private void OnBeforeIntrospectTokenEvent(TsgcHTTP_OAuth2_Client Sender, ref string URL, ref string Parameters, ref bool Handled)
        {
            DoLog("Before Introspect Token: " + URL);
        }
```
