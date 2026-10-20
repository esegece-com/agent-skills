# TsgcGaugeFeedSource_MQTT - Example

Extracted from `frmMain.pas` in the **Gauges/Delphi/MQTTLive** demo: the interface `uses` clause, the `TsgcGaugeFeedSource_MQTT` instance declarations and the routines that use them.

API reference: [TsgcGaugeFeedSource_MQTT](../reference/api/TsgcGaugeFeedSource_MQTT.md)
Source demo: `Gauges/Delphi/MQTTLive` (file `frmMain.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Classes, Graphics, Controls, Forms, StdCtrls,
  ExtCtrls, Math, WinSock,
{$IF CompilerVersion >= 20}
  pngimage,
{$IFEND}
  // sgcWebSockets
  sgcWebSocket_Classes, sgcWebSocket, sgcWebSocket_Protocols,
  sgcWebSocket_Protocol_MQTT_Message, sgcWebSocket_Protocol_MQTT_Client,
  sgcWebSocket_Types,
  // sgc
  sgcGauges_Types, sgcGauges_Model, sgcGauges_VCL, sgcGaugesWS_Source,
  sgcGaugesWS_Source_MQTT;

    Feed: TsgcGaugeFeedSource_MQTT;

{ ... truncated, see the full demo at Gauges/Delphi/MQTTLive/frmMain.pas }
```

