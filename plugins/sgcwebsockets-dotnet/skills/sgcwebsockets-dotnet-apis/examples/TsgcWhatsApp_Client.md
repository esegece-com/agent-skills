# TsgcWhatsApp_Client - Example

From the shipped demo `50.Other\05.WhatsApp\WhatsApp\FRMWhatsApp.cs`, trimmed to the parts that touch
`TsgcWhatsApp_Client`. Open the demo for the whole program.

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

        TsgcWhatsApp_Client whatsapp;
        public FRMWhatsApp()
        {
            InitializeComponent();

            whatsapp = new TsgcWhatsApp_Client();
            whatsapp.NotifyEvents = TwsNotifyEvent.neAsynchronous; // for testing purposes
            whatsapp.OnWhatsAppMessageReceived += OnWhatsAppMessageReceivedEvent;
            whatsapp.OnWhatsAppMessageSent += OnWhatsAppMessageSentEvent;
            whatsapp.OnWhatsAppRawMessage += OnWhatsAppRawMessageEvent;
            whatsapp.OnWhatsAppException += OnWhatsAppExceptionEvent;
            whatsapp.OnWhatsAppBeforeSubscribe += OnWhatsAppBeforeSubscribeEvent;
        }

        private void OnWhatsAppMessageReceivedEvent(TsgcWhatsApp_Client Sender, TsgcWhatsApp_Receive_Message Message, ref bool MarkAsRead)
        {
            DoLog("Message Received: [" + Message.From + "] " + Message.Text);
            MarkAsRead = true;
        }

        private void OnWhatsAppMessageSentEvent(TsgcWhatsApp_Client Sender, TsgcWhatsApp_Receive_Message Message, TsgcWhatsAppSendMessageStatusType Status)
        {
            string status = "unknown";
            if (Status == TsgcWhatsAppSendMessageStatusType.wapsmstRead)
            {
                status = "read";
            }
            else if (Status == TsgcWhatsAppSendMessageStatusType.wapsmstSent)
            {
                status = "sent";
            }
            else if (Status == TsgcWhatsAppSendMessageStatusType.wapsmstDelivered)
            {
                status = "delivered";
            }

            DoLog("Message Sent: " + Message.Id + " [" + status + "]");
        }

        private void OnWhatsAppRawMessageEvent(TsgcWhatsApp_Client Sender, string Message, ref bool Handled)
        {

        }

        private void OnWhatsAppExceptionEvent(TsgcWhatsApp_Client Sender, Exception e)
        {

        }

        private void OnWhatsAppBeforeSubscribeEvent(TsgcWhatsApp_Client Sender, TsgcWSHTTPRequestInfo RequestInfo, ref bool Accept)
        {

        }
```
