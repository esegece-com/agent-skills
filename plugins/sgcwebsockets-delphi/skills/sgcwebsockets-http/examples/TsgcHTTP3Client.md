# TsgcHTTP3Client - Example

Full source of `FBenchmarkHTTP.pas` from the **20.HTTP_Protocol/14.Benchmark_HTTP2_vs_HTTP3** demo, which uses `TsgcHTTP3Client`.

API reference: [TsgcHTTP3Client](../reference/api/TsgcHTTP3Client.md)
Source demo: `20.HTTP_Protocol/14.Benchmark_HTTP2_vs_HTTP3` (file `FBenchmarkHTTP.pas`)

```pascal
{ ***************************************************************************
  sgcWebSocket component

  written by eSeGeCe
  copyright © 2026
  Email : info@esegece.com
  Web : https://www.esegece.com
  *************************************************************************** }

unit FBenchmarkHTTP;

interface

uses
  Windows, Messages, SysUtils, Variants, Classes, Graphics, Controls, Forms,
  Dialogs, StdCtrls, ExtCtrls, ComCtrls, Math,
  // sgc
  sgcHTTP, sgcQUIC;

type
  TBenchmarkResult = record
    Protocol: string;
    Iterations: Integer;
    TotalMs: Double;
    AvgMs: Double;
    MinMs: Double;
    MaxMs: Double;
    Errors: Integer;
    BytesReceived: Int64;
  end;

  TfrmBenchmarkHTTP = class(TForm)
    pnlTop: TPanel;
    lblURL: TLabel;
    lblIterations: TLabel;
    lblConcurrent: TLabel;
    lblStatus: TLabel;
    edtURL: TEdit;
    edtIterations: TEdit;
    edtConcurrent: TEdit;
    btnStart: TButton;
    chkVerifyCert: TCheckBox;
    pbProgress: TProgressBar;
    pnlResults: TPanel;
    memoResults: TMemo;
    procedure FormCreate(Sender: TObject);
    procedure FormDestroy(Sender: TObject);
    procedure btnStartClick(Sender: TObject);
  private
    FHTTP2: TsgcHTTP2Client;
    FHTTP3: TsgcHTTP3Client;
    FRunning: Boolean;
    procedure Log(const aMsg: string);
    function RunHTTP2Benchmark(const aURL: string; aIterations: Integer)
      : TBenchmarkResult;
    function RunHTTP3Benchmark(const aURL: string; aIterations: Integer)
      : TBenchmarkResult;
    procedure DisplayResults(const aH2, aH3: TBenchmarkResult);
    procedure UpdateStatus(const aMsg: string);
    function GetPlatform: string;
    function GetCompilerVersion: string;
  end;

var
  frmBenchmarkHTTP: TfrmBenchmarkHTTP;

implementation

{$R *.dfm}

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

procedure TfrmBenchmarkHTTP.Log(const aMsg: string);
begin
  memoResults.Lines.Add(aMsg);
end;

procedure TfrmBenchmarkHTTP.UpdateStatus(const aMsg: string);
begin
  lblStatus.Caption := aMsg;
  Application.ProcessMessages;
end;

function TfrmBenchmarkHTTP.RunHTTP2Benchmark(const aURL: string;
  aIterations: Integer): TBenchmarkResult;
var
  I: Integer;
  vStart, vEnd, vIterStart, vIterEnd: Int64;
  vFreq: Int64;
  vElapsed: Double;
  vResponse: string;
begin
  Result.Protocol := 'HTTP/2';
  Result.Iterations := aIterations;
  Result.Errors := 0;
  Result.MinMs := MaxDouble;
  Result.MaxMs := 0;
  Result.BytesReceived := 0;

  QueryPerformanceFrequency(vFreq);

  FHTTP2.TLSOptions.VerifyCertificate := chkVerifyCert.Checked;

  // Warmup request
  UpdateStatus('HTTP/2: Warmup...');
  try
    FHTTP2.Get(aURL);
    FHTTP2.Disconnect;
  except
  end;

  QueryPerformanceCounter(vStart);

  for I := 1 to aIterations do
  begin
    UpdateStatus(Format('HTTP/2: Request %d / %d', [I, aIterations]));
    pbProgress.Position := pbProgress.Position + 1;
    Application.ProcessMessages;

    QueryPerformanceCounter(vIterStart);
    try
      vResponse := FHTTP2.Get(aURL);
      Result.BytesReceived := Result.BytesReceived + Length(vResponse);
    except
      on E: Exception do
      begin
        Inc(Result.Errors);
        Log(Format('  HTTP/2 error on iteration %d: %s', [I, E.Message]));
      end;
    end;

    try
      FHTTP2.Disconnect;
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

procedure TfrmBenchmarkHTTP.DisplayResults(const aH2, aH3: TBenchmarkResult);
var
  vDiff: Double;
  vWinner: string;
begin
  Log('');
  Log('================================================================');
  Log('                    BENCHMARK RESULTS');
  Log('================================================================');
  Log('');
  Log(Format('  Platform: %s', [GetPlatform]));
  Log(Format('  Compiler: %s', [GetCompilerVersion]));
  Log(Format('  URL: %s', [edtURL.Text]));
  Log(Format('  Iterations: %d', [aH2.Iterations]));
  Log('');
  Log('----------------------------------------------------------------');
  Log(Format('  %-20s %15s %15s', ['Metric', 'HTTP/2', 'HTTP/3']));
  Log('----------------------------------------------------------------');
  Log(Format('  %-20s %12.2f ms %12.2f ms', ['Total Time', aH2.TotalMs,
    aH3.TotalMs]));
  Log(Format('  %-20s %12.2f ms %12.2f ms', ['Average Time', aH2.AvgMs,
    aH3.AvgMs]));
  Log(Format('  %-20s %12.2f ms %12.2f ms', ['Min Time', aH2.MinMs,
    aH3.MinMs]));
  Log(Format('  %-20s %12.2f ms %12.2f ms', ['Max Time', aH2.MaxMs,
    aH3.MaxMs]));
  Log(Format('  %-20s %15d %15d', ['Errors', aH2.Errors, aH3.Errors]));
  Log(Format('  %-20s %12d KB %12d KB', ['Data Received',
    aH2.BytesReceived div 1024, aH3.BytesReceived div 1024]));
  Log('----------------------------------------------------------------');

  if (aH2.AvgMs > 0) and (aH3.AvgMs > 0) then
  begin
    if aH2.AvgMs < aH3.AvgMs then
    begin
      vDiff := ((aH3.AvgMs - aH2.AvgMs) / aH3.AvgMs) * 100;
      vWinner := 'HTTP/2';
    end
    else
    begin
      vDiff := ((aH2.AvgMs - aH3.AvgMs) / aH2.AvgMs) * 100;
      vWinner := 'HTTP/3';
    end;

    Log('');
    Log(Format('  Winner: %s (%.1f%% faster on average)', [vWinner, vDiff]));
  end;

  Log('');
  Log('================================================================');
end;

procedure TfrmBenchmarkHTTP.btnStartClick(Sender: TObject);
var
  vURL: string;
  vIterations: Integer;
  vH2Result, vH3Result: TBenchmarkResult;
begin
  if FRunning then
    Exit;

  vURL := Trim(edtURL.Text);
  if vURL = '' then
  begin
    ShowMessage('Please enter a URL.');
    Exit;
  end;

  vIterations := StrToIntDef(edtIterations.Text, 10);
  if vIterations < 1 then
    vIterations := 1;

  FRunning := True;
  btnStart.Enabled := False;
  memoResults.Lines.Clear;
  try
    Log(Format('Starting benchmark: %s x %d iterations', [vURL, vIterations]));
    Log(Format('Platform: %s | Compiler: %s',
      [GetPlatform, GetCompilerVersion]));
    Log(Format('Timestamp: %s', [FormatDateTime('yyyy-mm-dd hh:nn:ss', Now)]));
    Log('');

    pbProgress.Position := 0;
    pbProgress.Max := vIterations * 2;

    // Run HTTP/2 benchmark
    Log('--- Running HTTP/2 benchmark ---');
    vH2Result := RunHTTP2Benchmark(vURL, vIterations);
    Log(Format('HTTP/2 completed: %.2f ms total, %.2f ms avg',
      [vH2Result.TotalMs, vH2Result.AvgMs]));

    // Run HTTP/3 benchmark
    Log('');
    Log('--- Running HTTP/3 benchmark ---');
    vH3Result := RunHTTP3Benchmark(vURL, vIterations);
    Log(Format('HTTP/3 completed: %.2f ms total, %.2f ms avg',
      [vH3Result.TotalMs, vH3Result.AvgMs]));

    // Display comparison
    DisplayResults(vH2Result, vH3Result);

    UpdateStatus('Benchmark complete.');
  finally
    FRunning := False;
    btnStart.Enabled := True;
  end;
end;

function TfrmBenchmarkHTTP.GetPlatform: string;
begin
{$IFDEF WIN64}
  Result := 'Win64';
{$ELSE}
  Result := 'Win32';
{$ENDIF}
end;

function TfrmBenchmarkHTTP.GetCompilerVersion: string;
begin
{$IFDEF VER370}Result := 'Delphi 13';
{$ELSEIF Defined(VER360)}Result := 'Delphi 12 Athens';
{$ELSEIF Defined(VER350)}Result := 'Delphi 11 Alexandria';
{$ELSEIF Defined(VER340)}Result := 'Delphi 10.4 Sydney';
{$ELSEIF Defined(VER330)}Result := 'Delphi 10.3 Rio';
{$ELSEIF Defined(VER320)}Result := 'Delphi 10.2 Tokyo';
{$ELSEIF Defined(VER310)}Result := 'Delphi 10.1 Berlin';
{$ELSEIF Defined(VER300)}Result := 'Delphi 10 Seattle';
{$ELSEIF Defined(VER290)}Result := 'Delphi XE8';
{$ELSEIF Defined(VER280)}Result := 'Delphi XE7';
{$ELSEIF Defined(VER270)}Result := 'Delphi XE6';
{$ELSEIF Defined(VER260)}Result := 'Delphi XE5';
{$ELSEIF Defined(VER250)}Result := 'Delphi XE4';
{$ELSEIF Defined(VER240)}Result := 'Delphi XE3';
{$ELSEIF Defined(VER230)}Result := 'Delphi XE2';
{$ELSEIF Defined(VER220)}Result := 'Delphi XE';
{$ELSEIF Defined(VER210)}Result := 'Delphi 2010';
{$ELSEIF Defined(VER200)}Result := 'Delphi 2009';
{$ELSEIF Defined(VER150)}Result := 'Delphi 7';
{$ELSE}Result := 'Unknown';
{$ENDIF}
end;

end.
```

