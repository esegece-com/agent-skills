---
name: sgcui-gauges
description: Use for the eSeGeCe sgcGauges components in Delphi or C++Builder: radial, linear, digital, LED, LED bar, progress ring, VU meter, clock, compass and annunciator gauges, and live feed sources over WebSocket, MQTT and SSE.
compatibility: Requires Delphi 7 to Delphi 13 (FireMonkey from Delphi XE6), or C++Builder 2007 to 13. A valid eSeGeCe license is required.
metadata:
  author: eSeGeCe
  version: "2026.11.0"
  product: sgcUI
---

# sgcGauges

sgcGauges is a set of ten instrument controls: radial, linear, digital, LED,
LED bar, progress ring, VU meter, clock, compass and annunciator. Each type is
a framework neutral model with a VCL control and a FireMonkey control on top.
Values animate, thresholds raise events with hysteresis, and `Value` can be
written from any thread.

## When to use this skill

- Show a speed, a pressure, a level or a percentage as a dial, a bar or a ring
- Light a lamp or flash an alarm tile when a value crosses a limit
- Show a value as a 7 segment, 14 segment or dot matrix display
- Feed gauges from a worker thread without `Synchronize`
- Feed gauges from MQTT, WebSocket or Server-Sent Events JSON messages with no
  message handler code
- Render a gauge to PNG or SVG in a service with no window

For trends over time, load `sgcui-charts`. For dashboards of tiles, load
`sgcui-dashboard`. For the sgcWebSockets clients that feed the bridge, load
`sgcwebsockets-core` or `sgcwebsockets-mq`.

## Install and uses clause

The components are on the SGC Gauges palette page.

| Unit | What it gives you |
| --- | --- |
| `sgcGauges_VCL` / `sgcGauges_FMX` | every control, for example `TsgcVCLRadialGauge`, `TsgcFMXLinearGauge` |
| `sgcGauges_Model` | `TsgcCustomGauge`, scales, ranges (`TsgcGaugeRange`), pointers, thresholds (`TsgcGaugeThreshold`) |
| `sgcGauges_Types` | enums such as `grsHalf`, `gloVertical`, `glsThermometer`, `gtdBoth` |
| `sgcGauges_Radial`, `sgcGauges_Linear`, ... | the headless model classes such as `TsgcRadialGauge` |
| `sgcGaugesWS_Source`, `sgcGaugesWS_Source_MQTT`, `_WebSocket`, `_SSE` | the bridge feed sources (Registered, needs sgcWebSockets) |

FireMonkey controls exist from Delphi XE6.

## Before you start, ask the developer

If your host offers a structured question tool, for example Claude Code's
`AskUserQuestion`, use it. Otherwise ask in chat before writing code:

1. **VCL or FireMonkey?** The class names differ (`TsgcVCL*`, `TsgcFMX*`);
   the properties are the same.
2. **Which edition?** sgcGauges is in the Professional licence bundle and
   above. Community has six types (radial, linear, digital in 7 segment, LED,
   LED bar, progress ring) and draws only the first scale and pointer. The VU
   meter, clock, compass and annunciator, extra scales and pointers, 14
   segment and dot matrix displays and the sgcWebSockets bridge are
   Registered only.
3. **What is the range of the value?** The default scale is 0 to 100 and a
   value is clamped when it is written, so the scale must be set first.
4. **Where do the values come from?** The main thread, a worker thread, or
   JSON messages from an sgcWebSockets client.
5. **What should happen at a limit?** A coloured range on the scale, a
   threshold event, or both.

## Components in this skill

| Gauge | VCL / FMX controls | Edition | Shows |
| --- | --- | --- | --- |
| Radial | `TsgcVCLRadialGauge`, `TsgcFMXRadialGauge` | Community | Dial with a full, half, quarter or custom arc |
| Linear | `TsgcVCLLinearGauge`, `TsgcFMXLinearGauge` | Community | Bar, thermometer or bullet graph with a target |
| Digital | `TsgcVCLDigitalGauge`, `TsgcFMXDigitalGauge` | Community (7 segment) | Segment or dot matrix display of a value or text |
| LED | `TsgcVCLLEDGauge`, `TsgcFMXLEDGauge` | Community | Lamp, on or off, optional blink |
| LED bar | `TsgcVCLLEDBarGauge`, `TsgcFMXLEDBarGauge` | Community | Row of LED segments with peak hold |
| Progress ring | `TsgcVCLProgressRingGauge`, `TsgcFMXProgressRingGauge` | Community | Ring with a percentage |
| VU meter | `TsgcVCLVUMeterGauge`, `TsgcFMXVUMeterGauge` | Registered | Audio level, needle or bar |
| Clock | `TsgcVCLClockGauge`, `TsgcFMXClockGauge` | Registered | Analogue clock, live or fixed time |
| Compass | `TsgcVCLCompassGauge`, `TsgcFMXCompassGauge` | Registered | Heading, rotating card or needle |
| Annunciator | `TsgcVCLAnnunciatorGauge`, `TsgcFMXAnnunciatorGauge` | Registered | Grid of alarm tiles that flash until acknowledged |
| Feed sources | `TsgcGaugeFeedSource_MQTT`, `_WebSocket`, `_SSE` | Registered | Write JSON values from sgcWebSockets into gauges |

## Quickstart, VCL

A speedometer with a red band and an alarm lamp driven by a threshold:

```pascal
uses
  SysUtils, Classes, Controls, Forms,
  sgcGauges_Types, sgcGauges_Model, sgcGauges_VCL;

procedure TForm1.FormCreate(Sender: TObject);
var
  oRange: TsgcGaugeRange;
  oThreshold: TsgcGaugeThreshold;
begin
  FSpeed := TsgcVCLRadialGauge.Create(Self);
  FSpeed.Parent := Self;
  FSpeed.SetBounds(16, 16, 240, 240);
  FSpeed.Title := 'Speed';
  FSpeed.Units := 'km/h';
  // set the range before the value: a value is clamped when written
  FSpeed.Scales[0].Maximum := 260;
  FSpeed.Scales[0].MajorInterval := 20;
  // a red band at the end of the scale, colours are $AARRGGBB
  oRange := FSpeed.Scales[0].Ranges.Add;
  oRange.StartValue := 200;
  oRange.EndValue := 260;
  oRange.Color := $FFE34948;
  // on at 200 km/h, off again below 190 km/h
  oThreshold := FSpeed.Thresholds.Add;
  oThreshold.Value := 200;
  oThreshold.Hysteresis := 10;
  oThreshold.Direction := gtdBoth;
  FSpeed.OnThreshold := SpeedThreshold;

  FAlarm := TsgcVCLLEDGauge.Create(Self);
  FAlarm.Parent := Self;
  FAlarm.SetBounds(272, 16, 48, 48);
  FAlarm.OnColor := $FFE34948;
  FAlarm.Blink := True;
  // the needle moves from 0 to 120 in 300 ms
  FSpeed.Value := 120;
end;

procedure TForm1.SpeedThreshold(Sender: TObject;
  aThreshold: TsgcGaugeThreshold; aValue: Double; aRising: Boolean);
begin
  // called in the main thread, whatever thread wrote the value
  FAlarm.Active := aRising;
end;
```

## Quickstart, FireMonkey

```pascal
uses
  System.SysUtils, System.Classes, FMX.Types, FMX.Forms,
  sgcUICore_Theme, sgcGauges_Types, sgcGauges_Model, sgcGauges_FMX;

procedure TForm2.FormCreate(Sender: TObject);
begin
  FPressure := TsgcFMXRadialGauge.Create(Self);
  FPressure.Parent := Self;
  FPressure.SetBounds(16, 16, 240, 160);
  FPressure.RadialStyle := grsHalf;
  FPressure.Theme := utDark;
  FPressure.Title := 'Pressure';
  FPressure.Units := 'bar';
  FPressure.ValueFormat := '0.0';
  FPressure.Scales[0].Maximum := 10;
  FLevel := TsgcFMXLinearGauge.Create(Self);
  FLevel.Parent := Self;
  FLevel.SetBounds(272, 16, 80, 240);
  FLevel.Orientation := gloVertical;
  FLevel.LinearStyle := glsThermometer;
  FLevel.Theme := utDark;
  FLevel.Units := '%';
  // Value may be written from any thread
  FPressure.Value := 6.5;
  FLevel.Value := 72;
end;
```

## Live values from a thread or a feed

`Value` (and `SetValue`, and the pointer `Value` and `EndValue`) is thread
safe. The control repaints and fires `OnThreshold` in the main thread:

```pascal
uses
  Windows, SysUtils, Classes,
  sgcGauges_VCL;

type
  TSensorThread = class(TThread)
  private
    FGauge: TsgcVCLRadialGauge;
  protected
    procedure Execute; override;
  public
    constructor Create(aGauge: TsgcVCLRadialGauge);
  end;

constructor TSensorThread.Create(aGauge: TsgcVCLRadialGauge);
begin
  FGauge := aGauge;
  inherited Create(False);
end;

procedure TSensorThread.Execute;
begin
  while not Terminated do
  begin
    // Value is thread safe: no Synchronize needed
    FGauge.Value := Random(100);
    Sleep(250);
  end;
end;
```

For JSON messages that already arrive through sgcWebSockets, a feed source
writes the values with no message handler code. Registered edition, needs the
sgcGaugesWS package:

```pascal
uses
  SysUtils, Classes, Controls, Forms,
  sgcWebSocket, sgcGauges_VCL, sgcGaugesWS_Source,
  sgcGaugesWS_Source_WebSocket;

procedure TForm1.ConnectFeed;
var
  oBinding: TsgcGaugeFeedBinding;
begin
  FClient := TsgcWebSocketClient.Create(Self);
  FClient.URL := 'wss://feed.example.com/ticker';
  FFeed := TsgcGaugeFeedSource_WebSocket.Create(Self);
  // one binding writes one pointer of one gauge
  oBinding := FFeed.Bindings.Add;
  oBinding.Gauge := FSpeed;
  oBinding.ValuePath := 'data.price';
  oBinding.FilterPath := 'type';
  oBinding.FilterValue := 'ticker';
  // installs its own OnMessage handler and keeps the previous one
  FFeed.Client := FClient;
  // the source never connects, subscribes or reconnects: the client does
  FClient.Active := True;
end;
```

- `ValuePath` is a JSON path such as `price` or `data.items[0].v`. A message
  without that path is skipped by that binding, so partial updates are fine.
  Errors go to `OnError`.
- `Topic` (MQTT) and `EventName` (SSE) narrow a binding further.
  `PointerIndex` picks the pointer.
- `ProcessMessage` (WebSocket), `ProcessPublish` (MQTT) and `ProcessChunk`
  (SSE) apply a message as if the client had received it, which is handy in
  tests.
- `OnValue` and `OnError` run in the arrival thread: queue, do not touch
  controls there.

## Writing code for both editions

Test the define when a unit must build in Registered and Community:

```pascal
{$I sgcVer.inc}

interface

uses
  SysUtils, Classes, Controls, Forms,
  sgcGauges_Types, sgcGauges_Model, sgcGauges_VCL;

function CreateHeadingGauge(aForm: TForm): TsgcVCLCustomGauge;
begin
{$IFDEF SGC_GAUGES_ADVANCED}
  // Registered and Trial: the compass
  Result := TsgcVCLCompassGauge.Create(aForm);
  TsgcVCLCompassGauge(Result).Heading := 270;
{$ELSE}
  // Community: a full circle radial gauge from 0 to 360
  Result := TsgcVCLRadialGauge.Create(aForm);
  TsgcVCLRadialGauge(Result).Scales[0].Maximum := 360;
  TsgcVCLRadialGauge(Result).Scales[0].MajorInterval := 45;
  TsgcVCLRadialGauge(Result).Value := 270;
{$ENDIF}
  Result.Parent := aForm;
  Result.SetBounds(16, 16, 200, 200);
end;
```

## Things that catch people out

- A value is clamped to its scale when written, and the default scale is 0 to
  100. Set `Minimum` and `Maximum` first. Narrowing the range later clamps the
  stored values again.
- Only the value members are thread safe. Every other property belongs to the
  main thread.
- With `gtdRising` or `gtdFalling` the threshold event fires only when the
  threshold becomes active. Use `gtdBoth` to get the clear event too. After an
  event the value must leave the `Hysteresis` band before it fires again.
- A threshold draws a mark on the scale only when its `Color` is not 0.
  Colours are `$AARRGGBB` values.
- There is no animation at design time, for values loaded from the form file,
  for `SetValue` with animation off, or in a headless render, which always
  draws the target value.
- The gauges format numbers with their own `FormatSettings` and a '.'
  decimal separator by default, whatever the machine locale.
- With the bridge, keep the sgcUI and the sgcWebSockets source folders apart
  on the search path. Each folder has its own `sgcVer.inc`, and a unit reads
  the one of its own folder.

## Routing

- **Find a component**: `reference/components-index.md` lists every component and its `unit`, grouped by module.
- **Uses clause**: add the component's `unit:` value (shown on its API page) to your `uses` clause. Nothing compiles without it.
- **API detail**: `reference/api/<Component>.md` has the Properties, Events and Methods, each in both Delphi and C++Builder form. Where the help documents a component, the page also opens with an `Overview` section (what it is and how to set it up) and ends with `Method details` (parameters, return value, remarks and examples for each documented method).
- **Option / enum / event types**: property and event types link to `reference/types/<TypeName>.md`, which documents the sub-properties of option classes, the values of enums, and the parameter list of event handlers.
- **Examples**: `examples/index.md` is the full demo catalog; `examples/<Component>.md` is a focused, real usage snippet.
- **Concepts**: `concepts/overview.md` (getting started + uses-clause rule).
- **Version history**: `reference/history.md` lists what changed in each sgcUI release.

Only public and published members are documented. Method bodies, private fields and protected members are intentionally not included.

