# TsgcWSAPI_OpenAI - Example

From the shipped demo `15.AI\01.QuickStart\06.RealTime\OpenAI_RealTime\FRMOpenAI_RealTime.cs`, trimmed to the parts that touch
`TsgcWSAPI_OpenAI`. Open the demo for the whole program.

```csharp
using System;
using System.Windows.Forms;
using esegece.sgcWebSockets;

        readonly TsgcWSAPI_OpenAI WSOpenAI;
        public FRMOpenAI_RealTime()
        {
            InitializeComponent();

            WSClient = new TsgcWebSocketClient();
            // The transport connect/disconnect/exception events live on the client
            // (the API wrapper does not republish them), exactly like the Delphi
            // WSOpenAIConnect/Disconnect/Exception handlers.
            WSClient.OnConnect += OnConnectEvent;
            WSClient.OnDisconnect += OnDisconnectEvent;
            WSClient.OnException += OnExceptionEvent;

            WSOpenAI = new TsgcWSAPI_OpenAI();
            // The OpenAI-specific events live on the API component.
            WSOpenAI.OnOpenAIError += OnOpenAIErrorEvent;
            WSOpenAI.OnOpenAIAudioTranscriptionDelta += OnOpenAIAudioTranscriptionDeltaEvent;
            WSOpenAI.OnOpenAIAudioTranscriptionCompleted += OnOpenAIAudioTranscriptionCompletedEvent;

            cboProvider.SelectedIndex = 0;
            DoProviderChange();
        }
```
