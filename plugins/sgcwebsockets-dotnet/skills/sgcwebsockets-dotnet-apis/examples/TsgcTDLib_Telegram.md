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

        private void OnBeforeReadEventEvent(TsgcTDLib_Telegram Sender, string Text, ref bool Handled)
        {
            DoLog(Text);
            statusLog.Text = Text;
        }

        private void OnExceptionEvent(TsgcTDLib_Telegram Sender, Exception E)
        {
            DoLog("#exception: " + E.Message);
        }

        private void OnAuthenticationCodeEvent(TsgcTDLib_Telegram Sender, ref string Code)
        {
            Code = InputBox("Telegram", "Introduce Telegram Code");
        }

        private void OnAuthenticationPasswordEvent(TsgcTDLib_Telegram Sender, ref string Password)
        {
            Password = InputBox("Telegram", "Introduce Telegram Password");
        }

        private void OnAuthorizationStatusEvent(TsgcTDLib_Telegram Sender, string Status)
        {
            if (Status == "authorizationStateReady")
            {
                telegram.GetChats();
            }
        }

        private void OnConnectionStatusEvent(TsgcTDLib_Telegram Sender, string Status)
        {
            DoStatus(Status);
            if (Status == "authorizationStateReady")
            {
                telegram.GetChats();
            }
        }

        private void OnMessageTextEvent(TsgcTDLib_Telegram Sender, TsgcTDLib_Telegram_Client.TsgcTelegramMessageText MessageText)
        {
            DoLogMessage(MessageText.ChatId, MessageText.SenderUserId.ToString(), MessageText.Text);
        }

        private void OnMessageSponsoredEvent(TsgcTDLib_Telegram Sender, TsgcTDLib_Telegram_Client.TsgcTelegramMessageSponsored MessageSponsored)
        {
            DoLogMessage(MessageSponsored.MessageId, MessageSponsored.SponsorChartId, MessageSponsored.Text);
        }

        private void OnMessageVideoEvent(TsgcTDLib_Telegram Sender, TsgcTDLib_Telegram_Client.TsgcTelegramMessageVideo MessageVideo)
        {
            DoLogMessage(MessageVideo.ChatId, MessageVideo.SenderUserId.ToString(), MessageVideo.VideoId);
        }

        private void OnMessageDocumentEvent(TsgcTDLib_Telegram Sender, TsgcTDLib_Telegram_Client.TsgcTelegramMessageDocument MessageDocument)
        {
            DoLogMessage(MessageDocument.ChatId, MessageDocument.SenderUserId.ToString(), MessageDocument.FileName);
        }

        private void OnMessagePhotoEvent(TsgcTDLib_Telegram Sender, TsgcTDLib_Telegram_Client.TsgcTelegramMessagePhoto MessagePhoto)
        {
            DoLogMessage(MessagePhoto.ChatId, MessagePhoto.SenderUserId.ToString(), MessagePhoto.PhotoId);
        }

        private void OnNewChatEvent(TsgcTDLib_Telegram Sender, TsgcTDLib_Telegram_Client.TsgcTelegramChat Chat)
        {
            if (chats.ContainsKey(Chat.Title) == false)
            {
                chats.Add(Chat.Title, Chat.ChatId);
            }
            listChats.Items.Add(Chat.Title);
        }
```
