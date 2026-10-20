# TsgcChartDataSource_MQTT - Example

Extracted from `frmMain.pas` in the **Charts/Delphi/MQTTSensors** demo: the interface `uses` clause, the `TsgcChartDataSource_MQTT` instance declarations and the routines that use them.

API reference: [TsgcChartDataSource_MQTT](../reference/api/TsgcChartDataSource_MQTT.md)
Source demo: `Charts/Delphi/MQTTSensors` (file `frmMain.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Classes,
  Graphics, Controls, Forms, Dialogs,
  StdCtrls, ExtCtrls,
  // sgcWebSockets
  sgcWebSocket_Classes, sgcWebSocket, sgcWebSocket_Protocols,
  sgcWebSocket_Protocol_MQTT_Message, sgcWebSocket_Protocol_MQTT_Client,
  sgcWebSocket_Types,
  // sgcCharts
  sgcCharts_Types, sgcCharts_Axis, sgcCharts_Chart, sgcCharts_Series,
  sgcCharts_VCL, sgcCharts_DataSource, sgcChartsWS_DataSource_MQTT;

    dsTemperature: TsgcChartDataSource_MQTT;
    dsHumidity: TsgcChartDataSource_MQTT;
    dsPressure: TsgcChartDataSource_MQTT;

```

