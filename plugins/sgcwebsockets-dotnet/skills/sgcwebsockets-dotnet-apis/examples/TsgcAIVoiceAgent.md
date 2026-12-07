# TsgcAIVoiceAgent - Example

From the shipped demo `15.AI\02.Applications\09.VoiceAgent\VoiceAgent\Program.cs`, trimmed to the parts that touch
`TsgcAIVoiceAgent`. Open the demo for the whole program.

```csharp
using System;
using System.Data;
using System.Globalization;
using System.Text;
using System.Text.Json;
using esegece.sgcWebSockets;

        private static int Main(string[] args)
        {
            TsgcAIVoiceAgentProvider vProvider = TsgcAIVoiceAgentProvider.vapOpenAI;
            if (args.Length > 0 && string.Equals(args[0], "gemini", StringComparison.OrdinalIgnoreCase))
            {
                vProvider = TsgcAIVoiceAgentProvider.vapGemini;
            }

            string vApiKey = args.Length > 1 ? args[1] : string.Empty;
            if (vApiKey == string.Empty)
            {
                vApiKey = Environment.GetEnvironmentVariable(
                    vProvider == TsgcAIVoiceAgentProvider.vapGemini ? "GEMINI_API_KEY" : "OPENAI_API_KEY") ?? string.Empty;
            }

            if (vApiKey == string.Empty)
            {
                Console.WriteLine("Usage: VoiceAgent [openai|gemini] [api key]");
                Console.WriteLine("or set OPENAI_API_KEY / GEMINI_API_KEY.");
                return 1;
            }

            FProducts = CreateProducts();

            using (TsgcAIVoiceAgent oAgent = new TsgcAIVoiceAgent())
            {
                oAgent.Provider = vProvider;
                oAgent.OpenAIOptions.ApiKey = vApiKey;
                oAgent.GeminiOptions.ApiKey = vApiKey;
                oAgent.Instructions =
                    "You are the voice assistant of a small hardware store. Answer briefly. " +
                    "Use the tools to look up products, prices and stock, and to update the stock. " +
                    "Never invent products that the tools do not return.";
                oAgent.TurnDetection.Mode = TsgcAIVoiceAgentTurnDetectionMode.vtdServerVAD;
                oAgent.Audio.UseDevice = true;
                oAgent.BargeIn = true;
                AddTools(oAgent);

                oAgent.OnConnect += (s, e) => Log("connected");
                oAgent.OnDisconnect += (s, e) => Log("disconnected");
                oAgent.OnError += (s, e) => Log("error: " + e);
                oAgent.OnSessionCreated += (s, id) => Log("session " + id);
                oAgent.OnTurnStarted += (s, r) => Log("[" + RoleName(r) + " speaking]");
                oAgent.OnTurnEnded += (s, r, i) => Log("[" + RoleName(r) + (i ? " interrupted]" : " done]"));
                oAgent.OnBargeIn += (s, e) => Log("[barge-in]");
                oAgent.OnTranscript += (s, r, t, f) =>
                {
                    if (f)
                    {
                        Log(RoleName(r) + ": " + t);
                    }
                };
                oAgent.OnToolCall += OnToolCall;

                Log("starting " + (vProvider == TsgcAIVoiceAgentProvider.vapGemini ? "Gemini Live" : "OpenAI Realtime") + "...");
                try
                {
                    oAgent.Start();
                }
                catch (Exception E)
                {
                    Log("start failed: " + E.Message);
                    return 2;
                }

                Log("speak to the microphone. Commands: t <text>, i (interrupt), q (quit)");
                while (true)
                {
                    string vLine = Console.ReadLine();
                    if (vLine == null)
                    {
                        break;
                    }

                    vLine = vLine.Trim();
                    try
                    {
                        if (string.Equals(vLine, "q", StringComparison.OrdinalIgnoreCase))
                        {
                            break;
                        }
                        else if (string.Equals(vLine, "i", StringComparison.OrdinalIgnoreCase))
                        {
                            oAgent.Interrupt();
                        }
                        else if (vLine.StartsWith("t ", StringComparison.OrdinalIgnoreCase))
                        {
                            oAgent.SendText(vLine.Substring(2).Trim());
                        }
                        else if (!oAgent.Active)
                        {
                            Log("the agent is not active, q to quit");
                        }
                    }
                    catch (Exception E)
                    {
                        Log("error: " + E.Message);
                    }
                }

                oAgent.Stop();
            }

            return 0;
        }

        private static string RoleName(TsgcAIVoiceAgentRole aRole)
        {
            return aRole == TsgcAIVoiceAgentRole.varUser ? "user" : "agent";
        }

        private static void AddTools(TsgcAIVoiceAgent aAgent)
        {
            TsgcAIVoiceAgentTool oTool = aAgent.Tools.Add();
            oTool.Name = "find_products";
            oTool.Description = "Finds products whose name contains the query, optionally in one category " +
                "(Tools, Electrical, Paint, Hardware, Garden).";
            oTool.Parameters = "{\"type\":\"object\",\"properties\":{" +
                "\"query\":{\"type\":\"string\",\"description\":\"text to search in the product name\"}," +
                "\"category\":{\"type\":\"string\",\"description\":\"optional category\"}}}";

            oTool = aAgent.Tools.Add();
            oTool.Name = "get_product";
            oTool.Description = "Returns one product by id.";
            oTool.Parameters = "{\"type\":\"object\",\"properties\":{\"id\":{\"type\":\"integer\"}},\"required\":[\"id\"]}";

            oTool = aAgent.Tools.Add();
            oTool.Name = "update_stock";
            oTool.Description = "Sets the stock of a product.";
            oTool.Parameters = "{\"type\":\"object\",\"properties\":{\"id\":{\"type\":\"integer\"}," +
                "\"quantity\":{\"type\":\"integer\"}},\"required\":[\"id\",\"quantity\"]}";

            oTool = aAgent.Tools.Add();
            oTool.Name = "count_low_stock";
            oTool.Description = "Counts and lists the products whose stock is below the threshold.";
            oTool.Parameters = "{\"type\":\"object\",\"properties\":{\"threshold\":{\"type\":\"integer\"}},\"required\":[\"threshold\"]}";
        }
```
