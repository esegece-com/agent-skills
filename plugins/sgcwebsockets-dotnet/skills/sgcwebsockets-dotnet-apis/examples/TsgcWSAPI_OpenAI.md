# TsgcWSAPI_OpenAI - Example

From the shipped demo `15.AI\01.QuickStart\06.RealTime\AI_RealTime\FRMRealTime.cs`, trimmed to the parts that touch
`TsgcWSAPI_OpenAI`. Open the demo for the whole program.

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

        TsgcWSAPI_OpenAI WSOpenAI;
        public FRMRealTime()
        {
            InitializeComponent();

            WSOpenAI = new TsgcWSAPI_OpenAI();
            WSClient = new TsgcWSConnection();

            WSOpenAI.OnConnect += WSOpenAI_OnConnect;
            WSOpenAI.OnDisconnect += WSOpenAI_OnDisconnect;
            WSOpenAI.OnException += WSOpenAI_OnException;
            WSOpenAI.OnOpenAIError += WSOpenAI_OnOpenAIError;
            WSOpenAI.OnOpenAIAudioTranscriptionDelta += WSOpenAI_OnOpenAIAudioTranscriptionDelta;
            WSOpenAI.OnOpenAIAudioTranscriptionCompleted += WSOpenAI_OnOpenAIAudioTranscriptionCompleted;

            // hide azure tab initially
            for (int i = 1; i < pageProvider.TabCount; i++)
                pageProvider.TabPages[i].Parent = null;

            DoLoadSettings();
        }
```
