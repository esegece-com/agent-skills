# TsgcDiagramWSStatusSource

namespace: esegece.sgcDiagram
assembly: esegece.sgcDiagram.sgcWebSockets
host: none (model, shared by every host)
delphi: TsgcDiagramWSStatusSource (unit sgcDiagramWS_Status)

Add `using esegece.sgcDiagram;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Overview

TsgcDiagramWSStatusSource (unit sgcDiagramWS_Status, package sgcDiagramWS) feeds a TsgcDiagramStatusBinding from an sgcWebSockets client. Every message of Client is read as JSON and its values are pushed into Binding with SetValue. It needs sgcWebSockets and is part of the Registered edition (SGC_DIAGRAM_ADVANCED).

| Client | Messages read |
| --- | --- |
| TsgcWebSocketClient | Every text message. |
| TsgcWSPClient_MQTT | Every publish whose topic matches Topic, with the MQTT wildcards + and #; an empty Topic reads every publish. The source does not subscribe: the application subscribes the topics. |
| TsgcHTTP1Client | The data: lines of every server-sent event. The application starts the stream with Client.GetSSE. |

Other components are rejected with EsgcDiagramWSStatus. While the source is Active it installs its own handler on the message event of Client and keeps the handler that was there before: every message is first read into Binding, then passed to the application handler, which still fires. Setting Active to False, clearing Client or destroying the source restores the previous handler.

### .NET

The .NET bridge is TsgcDiagramWSStatusSource in the assembly and NuGet package esegece.sgcDiagram.sgcWebSockets, which depends on esegece.sgcDiagram and esegece.sgcWebSockets. The MQTT client is TsgcWSProtocol_MQTT_Client. The client events are .NET events, so the source adds its handler with += and removes only its own; the application handlers always fire. There is no free notification: disposing the client does not clear Client, so set Client to null first when the client goes away before the source. Set Binding to null before you dispose the binding, and dispose the source when the window closes.

### Example

```csharp
using esegece.sgcDiagram;
using esegece.sgcWebSockets;

public static class WSStatusSample
{
    public static TsgcDiagramWSStatusSource Connect(TsgcDiagramStatusBinding aBinding, TsgcWebSocketClient aClient)
    {
        var oSource = new TsgcDiagramWSStatusSource();
        oSource.Binding = aBinding;
        oSource.Client = aClient;
        oSource.Mode = TsgcDiagramWSStatusMode.wsmObject;
        return oSource;
    }
}
```

## Properties

| Property | Type |
| --- | --- |
| `bool Active { get; set; }` | `bool` |
| `TsgcDiagramStatusBinding Binding { get; set; }` | `TsgcDiagramStatusBinding` |
| `object Client { get; set; }` | `object` |
| `string FieldPath { get; set; }` | `string` |
| `string KeyPath { get; set; }` | `string` |
| `TsgcDiagramWSStatusMode Mode { get; set; }` | [TsgcDiagramWSStatusMode](../types/TsgcDiagramWSStatusMode.md) |
| `string Topic { get; set; }` | `string` |
| `string ValuePath { get; set; }` | `string` |

## Events

| Event | Handler |
| --- | --- |
| `OnMessage` | [TsgcDiagramWSStatusMessageEvent](../types/TsgcDiagramWSStatusMessageEvent.md) |

## Methods

| Method | Returns |
| --- | --- |
| `void Dispose()` | `void` |
| `int ProcessChunk(string aText)` | `int` |
| `bool ProcessMessage(string aText)` | `bool` |
| `bool ProcessPublish(string aTopic, string aText)` | `bool` |
| `void ResetStream()` | `void` |

