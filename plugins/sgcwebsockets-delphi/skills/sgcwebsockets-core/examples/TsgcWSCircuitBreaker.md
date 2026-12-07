# TsgcWSCircuitBreaker - Example

Extracted from `uCircuitBreakerDemo.pas` in the **04.WebSocket_Other_Samples/15.CircuitBreaker** demo: the interface `uses` clause, the `TsgcWSCircuitBreaker` instance declarations and the routines that use them.

API reference: [TsgcWSCircuitBreaker](../reference/api/TsgcWSCircuitBreaker.md)
Source demo: `04.WebSocket_Other_Samples/15.CircuitBreaker` (file `uCircuitBreakerDemo.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Variants, Classes, Graphics, Controls, Forms,
  Dialogs, StdCtrls, ExtCtrls, Spin,
  // sgc
  sgcBase_Classes, sgcBase_Helpers, sgcWebSocket_Classes, sgcWebSocket_Types,
  sgcWebSocket_CircuitBreaker,
  sgcHTTP_API, sgcHTTP_API_OpenAI, sgcHTTP_API_Anthropic, sgcHTTP_API_Gemini;

    CircuitBreaker: TsgcWSCircuitBreaker;

procedure TfrmCircuitBreakerDemo.FormCreate(Sender: TObject);
begin
  // Instantiate the 3 AI clients at runtime (not on the design palette).
  OpenAIClient := TsgcHTTP_API_OpenAI.Create(Self);
  AnthropicClient := TsgcHTTP_API_Anthropic.Create(Self);
  GeminiClient := TsgcHTTP_API_Gemini.Create(Self);

  OpenAIClient.TLSOptions.IOHandler := iohNativeTLS;
  AnthropicClient.TLSOptions.IOHandler := iohNativeTLS;
  GeminiClient.TLSOptions.IOHandler := iohNativeTLS;

  OpenAIClient.ReadTimeout := 5000;
  AnthropicClient.ReadTimeout := 5000;
  GeminiClient.ReadTimeout := 5000;

  // One breaker, three clients. Each client automatically enforces the
  // breaker before every HTTP call (per-host circuit, keyed by URL host).
  OpenAIClient.CircuitBreaker := CircuitBreaker;
  AnthropicClient.CircuitBreaker := CircuitBreaker;
  GeminiClient.CircuitBreaker := CircuitBreaker;

  CircuitBreaker.OnStateChange := CircuitBreakerStateChange;
  CircuitBreaker.OnCallRejected := CircuitBreakerCallRejected;
  CircuitBreaker.OnFailureRecorded := CircuitBreakerFailureRecorded;

  CircuitBreaker.Thresholds.FailureCount := spnFailureCount.Value;
  CircuitBreaker.Recovery.CooldownSec := spnCooldown.Value;

  lblOpenAIHost.Caption := 'host: ' + CS_OPENAI_HOST;
  lblAnthropicHost.Caption := 'host: ' + CS_ANTHROPIC_HOST;
  lblGeminiHost.Caption := 'host: ' + CS_GEMINI_HOST;

  DoLog('Circuit Breaker FALLBACK CHAIN demo ready.');
  DoLog('Chain order: OpenAI -> Anthropic -> Gemini.');
  DoLog('Trip OpenAI with the Flood button, then click "Call AI" - ' +
    'it will skip OpenAI and get served by Anthropic.');
end;

procedure TfrmCircuitBreakerDemo.btnApplyClick(Sender: TObject);
begin
  CircuitBreaker.Thresholds.FailureCount := spnFailureCount.Value;
  CircuitBreaker.Recovery.CooldownSec := spnCooldown.Value;
  DoLog('Config applied: FailCount=' +
    IntToStr(CircuitBreaker.Thresholds.FailureCount) + ', Cooldown=' +
    IntToStr(CircuitBreaker.Recovery.CooldownSec) + 's');
end;

function TfrmCircuitBreakerDemo.CallProviderChecked(const aLabel, aHost,
  aURL: string; aClient: TsgcHTTPAPI_client; aHeaders: TStrings): Boolean;
var
  vStart: Cardinal;
  vResp: string;
begin
  Result := False;

  // Key insight: if circuit is Open, skip in microseconds - no HTTP call,
  // no timeout wait. Fallback chain moves on to the next provider.
  if not CircuitBreaker.IsCallAllowed(aHost) then
  begin
    DoLog('[SKIP] ' + aHost + ' (circuit open) -> trying next provider');
    Exit;
  end;

  vStart := GetTickCount;
  try
    // Client has CircuitBreaker assigned - success/failure recorded
    // automatically. Do NOT call RecordSuccess/RecordFailure here.
    vResp := aClient.Get(aURL, aHeaders);
    DoLog('[OK] ' + aHost + ' returned 200 in ' +
      IntToStr(GetTickCount - vStart) + 'ms (response length=' +
      IntToStr(Length(vResp)) + ')');
    DoLog('Answer came from: ' + aHost + ' (' + aLabel + ')');
    Result := True;
  except
    on E: Exception do
    begin
      DoLog('[FAIL] ' + aHost + ': ' + E.ClassName + ' - ' + E.Message);
      Result := False;
    end;
  end;
end;

function TfrmCircuitBreakerDemo.TryOpenAI: Boolean;
var
  oHeaders: TStrings;
begin
  // Pre-check saves us from allocating headers / touching the client when
  // the circuit is already open.
  if not CircuitBreaker.IsCallAllowed(CS_OPENAI_HOST) then
  begin
    DoLog('[SKIP] ' + CS_OPENAI_HOST +
      ' (circuit open) -> trying next provider');
    Result := False;
    Exit;
  end;
  oHeaders := BuildOpenAIHeaders;
  try
    Result := CallProviderChecked('OpenAI', CS_OPENAI_HOST, BuildOpenAIURL,
      OpenAIClient, oHeaders);
  finally
    sgcFree(oHeaders);
  end;
end;

function TfrmCircuitBreakerDemo.TryAnthropic: Boolean;
var
  oHeaders: TStrings;
begin
  if not CircuitBreaker.IsCallAllowed(CS_ANTHROPIC_HOST) then
  begin
    DoLog('[SKIP] ' + CS_ANTHROPIC_HOST +
      ' (circuit open) -> trying next provider');
    Result := False;
    Exit;
  end;
  oHeaders := BuildAnthropicHeaders;
  try
    Result := CallProviderChecked('Anthropic', CS_ANTHROPIC_HOST,
      BuildAnthropicURL, AnthropicClient, oHeaders);
  finally
    sgcFree(oHeaders);
  end;
end;

function TfrmCircuitBreakerDemo.TryGemini: Boolean;
var
  oHeaders: TStrings;
begin
  if not CircuitBreaker.IsCallAllowed(CS_GEMINI_HOST) then
  begin
    DoLog('[SKIP] ' + CS_GEMINI_HOST +
      ' (circuit open) -> trying next provider');
    Result := False;
    Exit;
  end;
  oHeaders := BuildGeminiHeaders;
  try
    Result := CallProviderChecked('Gemini', CS_GEMINI_HOST, BuildGeminiURL,
      GeminiClient, oHeaders);
  finally
    if Assigned(oHeaders) then
      sgcFree(oHeaders);
  end;
end;

procedure TfrmCircuitBreakerDemo.btnFloodOpenAIClick(Sender: TObject);
var
  i: Integer;
  vStart: Cardinal;
  vKey: string;
  oHeaders: TStringList;
begin
  DoLog('----- Flood OpenAI x5 (invalid key) to trip its circuit -----');
  // Intentionally use a known-bad key to force failures.
  vKey := 'invalid-key-to-trip-circuit';
  OpenAIClient.OpenAIOptions.ApiKey := vKey;
  for i := 1 to 5 do
  begin
    if not CircuitBreaker.IsCallAllowed(CS_OPENAI_HOST) then
    begin
      DoLog('[SKIP] ' + CS_OPENAI_HOST + ' (circuit already open) call #' +
        IntToStr(i));
      Continue;
    end;
    oHeaders := TStringList.Create;
    try
      oHeaders.Add('Authorization: Bearer ' + vKey);
      vStart := GetTickCount;
      try
        OpenAIClient.Get(CS_OPENAI_URL, oHeaders);
        DoLog('[OK?] ' + CS_OPENAI_HOST + ' call #' + IntToStr(i) + ' in ' +
          IntToStr(GetTickCount - vStart) + 'ms');
      except
        on E: Exception do
          DoLog('[FAIL] ' + CS_OPENAI_HOST + ' call #' + IntToStr(i) + ': ' +
            E.Message);
      end;
    finally
      sgcFree(oHeaders);
    end;
    Application.ProcessMessages;
  end;
  DoLog('Flood complete. OpenAI should now be OPEN; ' +
    'click "Call AI" to see the chain fall through to Anthropic.');
end;

procedure TfrmCircuitBreakerDemo.btnResetAllClick(Sender: TObject);
begin
  CircuitBreaker.ResetAll;
  DoLog('All circuits reset.');
end;

procedure TfrmCircuitBreakerDemo.CircuitBreakerStateChange(Sender: TObject;
  const aKey: string; aOldState, aNewState: TsgcCircuitState);
begin
  DoLog('[STATE] ' + aKey + ': ' + StateToStr(aOldState) + ' -> ' +
    StateToStr(aNewState));
end;

procedure TfrmCircuitBreakerDemo.CircuitBreakerCallRejected(Sender: TObject;
  const aKey, aReason: string);
begin
  DoLog('[REJECTED] ' + aKey + ' (' + aReason + ')');
end;

procedure TfrmCircuitBreakerDemo.CircuitBreakerFailureRecorded(Sender: TObject;
  const aKey, aException: string);
begin
  DoLog('[FAILURE] ' + aKey + ' -> ' + aException);
end;

procedure TfrmCircuitBreakerDemo.tmrStateTimer(Sender: TObject);

  procedure UpdateProvider(const aHost: string; aPanel: TPanel;
    aStateLabel, aStatsLabel: TLabel);
  var
    vState: TsgcCircuitState;
    vTotal: Int64;
    vRate: Double;
  begin
    vState := CircuitBreaker.GetState(aHost);
    vTotal := CircuitBreaker.GetTotalCalls(aHost);
    vRate := CircuitBreaker.GetFailureRate(aHost);
    PaintStatePanel(aPanel, aStateLabel, vState);
    aStatsLabel.Caption := Format('Calls: %d   Fail rate: %.0f %%',
      [vTotal, vRate]);
  end;

begin
  UpdateProvider(CS_OPENAI_HOST, pnlOpenAIState, lblOpenAIState,
    lblOpenAIStats);
  UpdateProvider(CS_ANTHROPIC_HOST, pnlAnthropicState, lblAnthropicState,
    lblAnthropicStats);
  UpdateProvider(CS_GEMINI_HOST, pnlGeminiState, lblGeminiState,
    lblGeminiStats);
end;

```

