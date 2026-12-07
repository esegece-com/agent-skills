# TsgcAIAgent - Example

From the shipped demo `15.AI\02.Applications\11.AIAgent\AIAgent\FRMAIAgent.cs`, trimmed to the parts that touch
`TsgcAIAgent`. Open the demo for the whole program.

```csharp
using System;
using System.Collections.Generic;
using System.Globalization;
using System.IO;
using System.Text.Encodings.Web;
using System.Text.Json;
using System.Threading;
using System.Windows.Forms;
using esegece.sgcWebSockets;

        private TsgcAIAgent FAgent;
        public FRMAIAgent()
        {
            InitializeComponent();

            FSessionId = "session-" + DateTime.Now.ToString("yyyyMMddHHmmss");

            // chat: provider, model or alias, aliases and one fallback (filled at Run)
            FChat = new TsgcAIChat();
            FChat.SessionId = FSessionId;
            FChat.SystemMessage = "You are the billing assistant of a small company. Use the tools to " +
                "read the invoices, never invent invoice data. Today is " +
                DateTime.Today.ToString("yyyy-MM-dd") + ". Amounts are in EUR.";
            FChat.OnFallback += ChatFallback;

            // guardrails: denied tools, approval for the tools that are not ReadOnly, PII redaction
            FGuardrails = new TsgcAIGuardrails();
            FGuardrails.ToolApproval = TsgcAIGuardrailsApproval.aigaNotReadOnly;
            FGuardrails.OnToolBlocked += GuardrailsToolBlocked;
            FChat.Guardrails = FGuardrails;

            // usage meter: prices every request, one budget per session
            FMeter = new TsgcAIUsageMeter();
            FMeter.Budgets.Add().Scope = TsgcAIUsageBudgetScope.aubsSession;
            FMeter.OnRecord += UsageMeterRecord;
            FMeter.OnBudgetExceeded += UsageMeterBudgetExceeded;
            FChat.UsageMeter = FMeter;

            // optional MCP server, a tool that changes after it was pinned stays blocked
            FMCP = new TsgcWSAPIClient_MCP();
            FMCP.MCPOptions.ToolPinning.Enabled = true;
            FMCP.MCPOptions.ToolPinning.FileName = Path.Combine(
                Path.GetDirectoryName(Application.ExecutablePath), "AIAgent_mcp_pins.json");
            FMCP.OnMCPToolChanged += MCPToolChanged;

            // agent: the tool loop on the chat
            FAgent = new TsgcAIAgent();
            FAgent.Chat = FChat;
            FAgent.Options.MaxSteps = 8;
            FAgent.OnStep += AgentStep;
            FAgent.OnToolApproval += AgentToolApproval;
            FAgent.OnUsage += AgentUsage;

            TsgcAIAgentTool oTool = FAgent.Tools.Add("list_unpaid_invoices",
                "Lists the unpaid invoices with number, customer, due date and amount.");
            oTool.ReadOnly = true;
            oTool.OnExecute += ToolListUnpaidInvoicesExecute;

            oTool = FAgent.Tools.Add("get_invoice",
                "Returns one invoice with the customer contact data, the status and the reminders sent.");
            oTool.AddParam("number", TsgcAIAgentToolParamType.aatpString, "Invoice number, for example INV-1001");
            oTool.ReadOnly = true;
            oTool.OnExecute += ToolGetInvoiceExecute;

            // not ReadOnly: the guardrails ask OnToolApproval before it runs
            oTool = FAgent.Tools.Add("send_reminder",
                "Sends a payment reminder e-mail to the customer of an unpaid invoice.");
            oTool.AddParam("number", TsgcAIAgentToolParamType.aatpString, "Invoice number, for example INV-1001");
            oTool.AddParam("message", TsgcAIAgentToolParamType.aatpString, "Text of the reminder");
            oTool.OnExecute += ToolSendReminderExecute;

            DoAddInvoice("INV-1001", "Northwind Traders", "anna.berg@northwind.example",
                "+34 600 111 222", "2026-09-15", "1250.00", false);
            DoAddInvoice("INV-1002", "Contoso Retail", "li.wei@contoso.example",
                "+44 20 7946 0123", "2026-10-01", "830.50", true);
            DoAddInvoice("INV-1003", "Fabrikam Tools", "mark.ruiz@fabrikam.example",
                "+1 555 010 0234", "2026-10-10", "2400.00", false);
            DoAddInvoice("INV-1004", "Adventure Works", "eva.novak@adventure.example",
                "+49 30 1234 5678", "2026-10-20", "560.00", true);
            DoAddInvoice("INV-1005", "Tailspin Toys", "sam.kent@tailspin.example",
                "+33 1 23 45 67 89", "2026-10-28", "975.25", false);
            DoAddInvoice("INV-1006", "Wide World Importers", "ola.hansen@wideworld.example",
                "+47 22 33 44 55", "2026-11-30", "3100.00", false);

            cbProvider.SelectedIndex = 0;
            cbFallbackProvider.SelectedIndex = 1;
            edModel.Text = "fast";
            DoUpdateInvoices();
            DoUpdateUsageLabel();
            DoSetRunning(false);
        }

        private static string GetStopReasonText(TsgcAIAgentStopReason aReason)
        {
            switch (aReason)
            {
                case TsgcAIAgentStopReason.aasrCompleted: return "completed";
                case TsgcAIAgentStopReason.aasrMaxSteps: return "stopped at MaxSteps";
                case TsgcAIAgentStopReason.aasrCancelled: return "cancelled";
                case TsgcAIAgentStopReason.aasrError: return "error";
                case TsgcAIAgentStopReason.aasrMaxTokens: return "stopped at the token limit (raise MaxTokens)";
                default: return "none";
            }
        }

        private void AgentStep(object Sender, TsgcAIAgentStep aStep)
        {
            string vText;
            switch (aStep.Kind)
            {
                case TsgcAIAgentStepKind.aaskModelText:
                    vText = "model: " + aStep.Content;
                    break;
                case TsgcAIAgentStepKind.aaskToolCall:
                    vText = "tool call: " + aStep.ToolName + " " + aStep.Arguments;
                    break;
                case TsgcAIAgentStepKind.aaskToolResult:
                    vText = "tool result: " + aStep.ToolName + " -> " + aStep.Content;
                    break;
                case TsgcAIAgentStepKind.aaskToolDenied:
                    vText = "tool denied: " + aStep.ToolName + " -> " + aStep.Content;
                    break;
                case TsgcAIAgentStepKind.aaskFinal:
                    vText = "final answer received";
                    break;
                default:
                    vText = "";
                    break;
            }
            DoLog(string.Format("[step {0}] {1}", aStep.Index, vText));
        }
```
