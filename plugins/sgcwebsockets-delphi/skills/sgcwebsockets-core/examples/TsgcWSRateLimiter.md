# TsgcWSRateLimiter - Example

Extracted from `uRateLimiterDemo.pas` in the **04.WebSocket_Other_Samples/14.RateLimiter** demo: the interface `uses` clause, the `TsgcWSRateLimiter` instance declarations and the routines that use them.

API reference: [TsgcWSRateLimiter](../reference/api/TsgcWSRateLimiter.md)
Source demo: `04.WebSocket_Other_Samples/14.RateLimiter` (file `uRateLimiterDemo.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Variants, Classes, Graphics, Controls, Forms,
  Dialogs, StdCtrls, ExtCtrls, Spin,
  // sgc
  sgcWebSocket_Classes, sgcWebSocket_Types, sgcWebSocket,
  sgcBase_Classes, sgcTCP_Classes, sgcSocket_Classes,
  sgcWebSocket_Server, sgcWebSocket_Server_RateLimiter,
  sgcWebSocket_Classes_Indy, sgcWebSocket_Client_Base, sgcWebSocket_Client;

    RateLimiter: TsgcWSRateLimiter;

procedure TfrmRateLimiterDemo.btnStartServerClick(Sender: TObject);
begin
  Server.Port := spinPort.Value;
  Server.RateLimiter := RateLimiter;
  Server.Active := True;
  lblServerStatus.Caption := 'Running';
  lblServerStatus.Font.Color := clGreen;
  DoLog('Server started on port ' + IntToStr(Server.Port) +
    ' with RateLimiter attached.');
end;

procedure TfrmRateLimiterDemo.btnApplyConfigClick(Sender: TObject);
begin
  RateLimiter.Enabled := True;
  RateLimiter.TokenBucket.Enabled := False;
  RateLimiter.SlidingWindow.Enabled := False;
  RateLimiter.FixedWindow.Enabled := False;
  RateLimiter.PerIP.Enabled := True;

  case rgStrategy.ItemIndex of
    0:
      begin
        RateLimiter.TokenBucket.Enabled := True;
        RateLimiter.TokenBucket.Capacity := spinCapacity.Value;
        RateLimiter.TokenBucket.RefillRate := spinRefill.Value;
        RateLimiter.TokenBucket.RefillIntervalMs := 1000;
        RateLimiter.PerIP.Strategy := rlsTokenBucket;
        RateLimiter.PerIP.MaxRequests := spinCapacity.Value;
        if spinRefill.Value > 0 then
          RateLimiter.PerIP.WindowSec := spinCapacity.Value div spinRefill.Value
        else
          RateLimiter.PerIP.WindowSec := 1;
        if RateLimiter.PerIP.WindowSec < 1 then
          RateLimiter.PerIP.WindowSec := 1;
        DoLog('Config applied: TokenBucket Capacity=' +
          IntToStr(spinCapacity.Value) + ' RefillRate=' +
          IntToStr(spinRefill.Value) + '/sec');
      end;
    1:
      begin
        RateLimiter.SlidingWindow.Enabled := True;
        RateLimiter.SlidingWindow.MaxRequests := spinCapacity.Value;
        RateLimiter.SlidingWindow.WindowSec := 5;
        RateLimiter.PerIP.Strategy := rlsSliding;
        RateLimiter.PerIP.MaxRequests := spinCapacity.Value;
        RateLimiter.PerIP.WindowSec := 5;
        DoLog('Config applied: SlidingWindow MaxRequests=' +
          IntToStr(spinCapacity.Value) + ' Window=5s');
      end;
    2:
      begin
        RateLimiter.FixedWindow.Enabled := True;
        RateLimiter.FixedWindow.MaxRequests := spinCapacity.Value;
        RateLimiter.FixedWindow.WindowSec := 5;
        RateLimiter.PerIP.Strategy := rlsFixed;
        RateLimiter.PerIP.MaxRequests := spinCapacity.Value;
        RateLimiter.PerIP.WindowSec := 5;
        DoLog('Config applied: FixedWindow MaxRequests=' +
          IntToStr(spinCapacity.Value) + ' Window=5s');
      end;
  end;

  RateLimiter.ResetAll;
  DoLog('Rate limiter state cleared.');
end;

procedure TfrmRateLimiterDemo.RateLimiterThrottled(Sender: TObject;
  const aKey, aReason: string; var Allow: Boolean);
begin
  if Allow then
    Inc(FConnRejected)
  else
    Inc(FMsgThrottled);
  DoLog('THROTTLED: ' + aKey + ' (' + aReason + ')');
end;

procedure TfrmRateLimiterDemo.RateLimiterStateChange(Sender: TObject;
  const aKey: string; aOldBucketSize, aNewBucketSize: Integer);
begin
  DoLog('[STATE] key=' + aKey + ' ' + IntToStr(aOldBucketSize) + ' -> ' +
    IntToStr(aNewBucketSize));
end;

procedure TfrmRateLimiterDemo.tmrStatsTimer(Sender: TObject);
begin
  if Assigned(RateLimiter) then
  begin
    lblStatConnAccepted.Caption := 'Connections accepted: ' +
      IntToStr(FConnAccepted);
    lblStatConnRejected.Caption := 'Connections rejected: ' +
      IntToStr(FConnRejected);
    lblStatMsgAccepted.Caption := 'Messages accepted: ' +
      IntToStr(FMsgAccepted);
    lblStatMsgThrottled.Caption := 'Messages throttled: ' +
      IntToStr(RateLimiter.Stats.TotalThrottled) + '  (Total req: ' +
      IntToStr(RateLimiter.Stats.TotalRequests) + ', Active keys: ' +
      IntToStr(RateLimiter.Stats.ActiveKeys) + ')';
  end;
end;

```

