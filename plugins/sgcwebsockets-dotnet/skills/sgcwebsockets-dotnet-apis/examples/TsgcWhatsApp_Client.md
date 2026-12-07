# TsgcWhatsApp_Client - Example

From the shipped demo `50.Other\05.WhatsApp\WhatsApp\FRMWhatsApp.cs`, trimmed to the parts that touch
`TsgcWhatsApp_Client`. Open the demo for the whole program.

```csharp
using System;
using System.Collections.Generic;
using System.IO;
using System.Windows.Forms;
using esegece.sgcWebSockets;

        TsgcWhatsApp_Client whatsapp;
        public FRMWhatsApp()
        {
            InitializeComponent();

            numbers = new WhatsAppNumbers();

            whatsapp = new TsgcWhatsApp_Client();
            whatsapp.OnMessageReceived += OnMessageReceivedEvent;
            whatsapp.OnMessageSent += OnMessageSentEvent;
            whatsapp.OnRawMessage += OnRawMessageEvent;

            // ... using neAsynchronous to update the memo control
            // ... in production set the value neNoSync
            whatsapp.NotifyEvents = TwsNotifyEvent.neAsynchronous;

            this.FormClosed += FRMWhatsApp_FormClosed;
        }
```
