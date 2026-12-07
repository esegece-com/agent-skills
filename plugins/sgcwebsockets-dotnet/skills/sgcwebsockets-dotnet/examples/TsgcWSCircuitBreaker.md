# TsgcWSCircuitBreaker - Example

From the shipped demo `04.WebSocket_Other_Samples\15.CircuitBreaker\CircuitBreaker\FRMCircuitBreaker.cs`, trimmed to the parts that touch
`TsgcWSCircuitBreaker`. Open the demo for the whole program.

```csharp
using System;
using System.Collections.Generic;
using System.Drawing;
using System.Windows.Forms;
using esegece.sgcWebSockets;

        TsgcWSCircuitBreaker CircuitBreaker;
        public FRMCircuitBreaker()
        {
            InitializeComponent();

            // Instantiate the 3 AI clients at runtime.
            OpenAIClient = new TsgcHTTP_API_OpenAI();
            AnthropicClient = new TsgcHTTP_API_Anthropic();
            GeminiClient = new TsgcHTTP_API_Gemini();

            OpenAIClient.ReadTimeout = 5000;
            AnthropicClient.ReadTimeout = 5000;
            GeminiClient.ReadTimeout = 5000;

            CircuitBreaker = new TsgcWSCircuitBreaker();

            // One breaker, three clients. Each client automatically enforces the
            // breaker before every HTTP call (per-host circuit, keyed by URL host).
            OpenAIClient.CircuitBreaker = CircuitBreaker;
            AnthropicClient.CircuitBreaker = CircuitBreaker;
            GeminiClient.CircuitBreaker = CircuitBreaker;

            CircuitBreaker.OnStateChange += CircuitBreakerStateChange;
            CircuitBreaker.OnCallRejected += CircuitBreakerCallRejected;
            CircuitBreaker.OnFailureRecorded += CircuitBreakerFailureRecorded;

            CircuitBreaker.Thresholds.FailureCount = (int)spnFailureCount.Value;
            CircuitBreaker.Recovery.CooldownSec = (int)spnCooldown.Value;

            lblOpenAIHost.Text = "host: " + CS_OPENAI_HOST;
            lblAnthropicHost.Text = "host: " + CS_ANTHROPIC_HOST;
            lblGeminiHost.Text = "host: " + CS_GEMINI_HOST;

            DoLog("Circuit Breaker FALLBACK CHAIN demo ready.");
            DoLog("Chain order: OpenAI -> Anthropic -> Gemini.");
            DoLog("Trip OpenAI with the Flood button, then click \"Call AI\" - " +
                "it will skip OpenAI and get served by Anthropic.");

            tmrState.Start();
        }
```
