# TsgcHTTPGoogleCloud_Calendar_Client - Example

From the shipped demo `20.HTTP_Protocol\03.Google\02.Google_Calendar\GoogleCalendar\FRMGoogleCalendar.cs`, trimmed to the parts that touch
`TsgcHTTPGoogleCloud_Calendar_Client`. Open the demo for the whole program.

```csharp
using System;
using System.Collections.Generic;
using System.ComponentModel;
using System.Data;
using System.Drawing;
using System.Globalization;
using System.IO;
using System.Linq;
using System.Text;
using System.Windows.Forms;
using esegece.sgcWebSockets;

        TsgcHTTPGoogleCloud_Calendar_Client GoogleCalendar;
        public FRMGoogleCalendar()
        {
            InitializeComponent();

            GoogleCalendar = new TsgcHTTPGoogleCloud_Calendar_Client();
            GoogleCalendar.GoogleCloudOptions.Authentication = TsgcGoogleCloudAuthentication.gcaOAuth2;
            GoogleCalendar.GoogleCloudOptions.JWT.Algorithm = TsgcHTTP_JWT_Algorithm.jwtRS256;
            GoogleCalendar.GoogleCloudOptions.JWT.API_Endpoint = "https://calendar.googleapis.com/";
            GoogleCalendar.GoogleCloudOptions.JWT.Expiry = 3600;
            GoogleCalendar.GoogleCloudOptions.OAuth2.LocalIP = "127.0.0.1";
            GoogleCalendar.GoogleCloudOptions.OAuth2.LocalPort = 8080;
            GoogleCalendar.LogFile.Enabled = false;
            GoogleCalendar.Scopes.CalendarAddOn = false;
            GoogleCalendar.Scopes.CalendarsReadOnly = false;
            GoogleCalendar.Scopes.CalendarsReadWrite = true;
            GoogleCalendar.Scopes.EventsReadOnly = false;
            GoogleCalendar.Scopes.EventsReadWrite = true;
            GoogleCalendar.Scopes.Settings = false;

            GoogleCalendar.OnAuthToken += GoogleCalendar_AuthToken;
            GoogleCalendar.OnError += GoogleCalendar_Error;

            // the .dfm ItemIndex values
            cboACL.SelectedIndex = 3;
            cboCalendarList.SelectedIndex = 3;
            cboCalendar.SelectedIndex = 2;
            cboEvent.SelectedIndex = 5;
            cboSettings.SelectedIndex = 1;
            cboEventsOrderBy.SelectedIndex = 1;

            FormCreate();
        }
```
