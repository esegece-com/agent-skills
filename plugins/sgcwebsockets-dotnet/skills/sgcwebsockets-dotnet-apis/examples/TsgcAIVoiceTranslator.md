# TsgcAIVoiceTranslator - Example

From the shipped demo `15.AI\02.Applications\10.VoiceTranslator\VoiceTranslator\FRMVoiceTranslator.cs`, trimmed to the parts that touch
`TsgcAIVoiceTranslator`. Open the demo for the whole program.

```csharp
using System;
using System.Windows.Forms;
using esegece.sgcWebSockets;

        TsgcAIVoiceTranslator Translator;
        public FRMVoiceTranslator()
        {
            InitializeComponent();

            edApiKey.Text = Environment.GetEnvironmentVariable("OPENAI_API_KEY") ?? "";
            cbLanguage.SelectedIndex = 1;

            // the translator is created on the UI thread, so its events (NotifyEvents
            // neAsynchronous) are raised on the UI thread and update the form directly
            Translator = new TsgcAIVoiceTranslator();
            // the microphone is streamed to OpenAI and the translated audio is
            // played on the default output device
            Translator.AudioCapture = true;
            Translator.AudioPlayback = true;
            Translator.OnSessionCreated += OnSessionCreatedEvent;
            Translator.OnInputTranscript += OnInputTranscriptEvent;
            Translator.OnOutputTranscript += OnOutputTranscriptEvent;
            Translator.OnSessionClosed += OnSessionClosedEvent;
            Translator.OnError += OnErrorEvent;
            DoUpdateButtons();
        }
```
