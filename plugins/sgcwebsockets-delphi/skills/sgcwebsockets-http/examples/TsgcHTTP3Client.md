# TsgcHTTP3Client - Example

Extracted from `FBenchmarkHTTP.pas` in the **20.HTTP_Protocol/14.Benchmark_HTTP2_vs_HTTP3** demo: the interface `uses` clause, the `TsgcHTTP3Client` instance declarations and the routines that use them.

API reference: [TsgcHTTP3Client](../reference/api/TsgcHTTP3Client.md)
Source demo: `20.HTTP_Protocol/14.Benchmark_HTTP2_vs_HTTP3` (file `FBenchmarkHTTP.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Variants, Classes, Graphics, Controls, Forms,
  Dialogs, StdCtrls, ExtCtrls, ComCtrls, Math,
  // sgc
  sgcHTTP, sgcQUIC;

    FHTTP3: TsgcHTTP3Client;

procedure TfrmBenchmarkHTTP.FormCreate(Sender: TObject);
begin
  FHTTP2 := TsgcHTTP2Client.Create(nil);
  FHTTP3 := TsgcHTTP3Client.Create(nil);
  FRunning := False;
  memoResults.Lines.Clear;
  Log('HTTP/2 vs HTTP/3 Benchmark Tool');
  Log('================================');
  Log(Format('Platform: %s | Compiler: %s', [GetPlatform, GetCompilerVersion]));
  Log('Enter a URL and number of iterations, then click "Run Benchmark".');
  Log('');
  Caption := Format('HTTP/2 vs HTTP/3 Benchmark [%s]', [GetPlatform]);
end;

procedure TfrmBenchmarkHTTP.FormDestroy(Sender: TObject);
begin
  FHTTP2.Free;
  FHTTP3.Free;
end;

function TfrmBenchmarkHTTP.RunHTTP3Benchmark(const aURL: string;
  aIterations: Integer): TBenchmarkResult;
var
  I: Integer;
  vStart, vEnd, vIterStart, vIterEnd: Int64;
  vFreq: Int64;
  vElapsed: Double;
  vResponse: string;
begin
  Result.Protocol := 'HTTP/3';
  Result.Iterations := aIterations;
  Result.Errors := 0;
  Result.MinMs := MaxDouble;
  Result.MaxMs := 0;
  Result.BytesReceived := 0;

  QueryPerformanceFrequency(vFreq);

  FHTTP3.TLSOptions.VerifyCertificate := chkVerifyCert.Checked;
  FHTTP3.ConnectTimeout := 10000;
  FHTTP3.ReadTimeout := 30000;

  // Warmup request
  UpdateStatus('HTTP/3: Warmup...');
  try
    FHTTP3.Get(aURL);
    FHTTP3.Disconnect;
  except
  end;

  QueryPerformanceCounter(vStart);

  for I := 1 to aIterations do
  begin
    UpdateStatus(Format('HTTP/3: Request %d / %d', [I, aIterations]));
    pbProgress.Position := pbProgress.Position + 1;
    Application.ProcessMessages;

    QueryPerformanceCounter(vIterStart);
    try
      vResponse := FHTTP3.Get(aURL);
      Result.BytesReceived := Result.BytesReceived + Length(vResponse);
    except
      on E: Exception do
      begin
        Inc(Result.Errors);
        Log(Format('  HTTP/3 error on iteration %d: %s', [I, E.Message]));
      end;
    end;

    try
      FHTTP3.Disconnect;
    except
    end;

    QueryPerformanceCounter(vIterEnd);
    vElapsed := (vIterEnd - vIterStart) / vFreq * 1000;

    if vElapsed < Result.MinMs then
      Result.MinMs := vElapsed;
    if vElapsed > Result.MaxMs then
      Result.MaxMs := vElapsed;
  end;

  QueryPerformanceCounter(vEnd);
  Result.TotalMs := (vEnd - vStart) / vFreq * 1000;
  Result.AvgMs := Result.TotalMs / aIterations;

  if Result.MinMs = MaxDouble then
    Result.MinMs := 0;
end;

```

