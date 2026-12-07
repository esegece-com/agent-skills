# TsgcTDLib_Telegram - Example

From the shipped demo `50.Other\01.Telegram_Client\Telegram\FRMTelegram.cs`, trimmed to the parts that touch
`TsgcTDLib_Telegram`. Open the demo for the whole program.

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

        TsgcTDLib_Telegram telegram;
        public Form1()
        {
            InitializeComponent();

            chats = new Dictionary<string, string>();

            telegram = new TsgcTDLib_Telegram();
            telegram.NotifyEvents = TwsNotifyEvent.neAsynchronous;
            telegram.OnBeforeReadEvent += OnBeforeReadEventEvent;
            telegram.OnAuthenticationCode += OnAuthenticationCodeEvent;
            telegram.OnAuthenticationPassword += OnAuthenticationPasswordEvent;
            telegram.OnAuthorizationStatus += OnAuthorizationStatusEvent;
            telegram.OnConnectionStatus += OnConnectionStatusEvent;
            telegram.OnMessageText += OnMessageTextEvent;
            telegram.OnMessageSponsored += OnMessageSponsoredEvent;
            telegram.OnMessageVideo += OnMessageVideoEvent;
            telegram.OnMessageDocument += OnMessageDocumentEvent;
            telegram.OnMessagePhoto += OnMessagePhotoEvent;
            telegram.OnNewChat += OnNewChatEvent;
            telegram.OnException += OnExceptionEvent;
        }
```
