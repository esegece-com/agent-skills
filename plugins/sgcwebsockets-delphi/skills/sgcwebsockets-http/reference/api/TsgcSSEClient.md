# TsgcSSEClient

unit: sgcHTTP_SSE_Client
Edition: Standard

Add `sgcHTTP_SSE_Client` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

TsgcSSEClient is a Server-Sent Events (EventSource) client that receives a text/event-stream over HTTP and reconnects automatically.

TsgcSSEClient connects to a URL that returns a `text/event-stream`, reads the stream on a background thread and fires an event for every message the server pushes. When the stream ends or the network fails, the client reconnects automatically and sends the `Last-Event-ID` header, so the server can resume the stream from the last event received. A `retry:` field sent by the server sets the reconnection delay for the rest of the session. The component is available in all editions and is registered in the **SGC HTTP** palette tab.

Follow the steps below to configure this component:

**1.** Create a new instance of **TsgcSSEClient** component and set the **URL** of the event stream.

**2.** Handle the **OnEvent** event and call **Open**. Example:

```pascal
uses
  sgcHTTP_SSE_Client;

oSSE := TsgcSSEClient.Create(nil);
oSSE.URL := 'https://www.example.com/events';
oSSE.OnEvent := OnSSEEvent;
oSSE.Open;

procedure TForm1.OnSSEEvent(Sender: TObject; const aEvent: TsgcSSEEvent);
begin
  ShowMessage(aEvent.EventType + ': ' + aEvent.Data);
end;
```

```cpp
#include "sgcHTTP_SSE_Client.hpp"

TsgcSSEClient *oSSE = new TsgcSSEClient(NULL);
oSSE->URL = "https://www.example.com/events";
oSSE->OnEvent = OnSSEEvent;
oSSE->Open();

void __fastcall TForm1::OnSSEEvent(TObject *Sender, TsgcSSEEvent* const aEvent)
{
  ShowMessage(aEvent->EventType + ": " + aEvent->Data);
}
```

How the client reacts to the server response:

- **200 with text/event-stream**: the stream opens, OnOpen fires and every event fires OnEvent.
- **3xx redirect**: the redirect is followed.
- **204 No Content**: the server asks the client to stop. The client closes without an error and does not reconnect.
- **Any other status, or a wrong content type**: OnError fires, then OnClose, and the client does not reconnect.
- **Network error or read timeout**: OnError fires and the client reconnects using ReconnectOptions.
- **End of the stream**: the client reconnects using ReconnectOptions.

ReconnectOptions.MaxAttempts counts consecutive failures, and the counter restarts every time a connection opens. Use **Headers** to add request headers such as a bearer token, and **OnBeforeConnect** to configure TLS, a proxy or authentication on the underlying TsgcHTTP1Client.

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `ReadyState: TsgcSSEReadyState (read-only)` | [TsgcSSEReadyState](../types/TsgcSSEReadyState.md) | `__property TsgcSSEReadyState ReadyState /* read-only */;` | Current state of the connection: connecting, open or closed. |
| `LastEventId: string` | `string` | `__property UnicodeString LastEventId;` | Id of the last event received, sent as Last-Event-ID when the client reconnects. |
| `URL: string` | `string` | `__property UnicodeString URL;` | Address of the event stream the client connects to. |
| `Headers: TStringList` | `TStringList` | `__property TStringList * Headers;` | Extra HTTP request headers sent with every connection attempt, one Name: Value pair per line. |
| `ReconnectOptions: TsgcSSEClient_ReconnectOptions` | [TsgcSSEClient_ReconnectOptions](../types/TsgcSSEClient_ReconnectOptions.md) | `__property TsgcSSEClient_ReconnectOptions * ReconnectOptions;` | Controls the automatic reconnection after the stream ends or a network error happens. |
| `NotifyEvents: TwsNotifyEvent` | [TwsNotifyEvent](../types/TwsNotifyEvent.md) | `__property TwsNotifyEvent NotifyEvents;` | Controls how the events are dispatched to the main thread. |
| `Version: String (read-only)` | `String` | `__property UnicodeString Version /* read-only */;` |  |

## Events

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `OnOpen: TsgcSSENotifyEvent` | [TsgcSSENotifyEvent](../types/TsgcSSENotifyEvent.md) | `__property TsgcSSENotifyEvent OnOpen;` | Fires when the server accepts the stream. |
| `OnEvent: TsgcSSEEventEvent` | [TsgcSSEEventEvent](../types/TsgcSSEEventEvent.md) | `__property TsgcSSEEventEvent OnEvent;` | Fires for every event received from the server. |
| `OnError: TsgcSSEErrorEvent` | [TsgcSSEErrorEvent](../types/TsgcSSEErrorEvent.md) | `__property TsgcSSEErrorEvent OnError;` | Fires when a connection attempt or the stream fails. |
| `OnReconnect: TsgcSSEReconnectEvent` | [TsgcSSEReconnectEvent](../types/TsgcSSEReconnectEvent.md) | `__property TsgcSSEReconnectEvent OnReconnect;` | Fires before every reconnection attempt so the delay can be changed or the reconnection cancelled. |
| `OnClose: TsgcSSENotifyEvent` | [TsgcSSENotifyEvent](../types/TsgcSSENotifyEvent.md) | `__property TsgcSSENotifyEvent OnClose;` | Fires when the client stops for good. |
| `OnBeforeConnect: TsgcSSEBeforeConnectEvent` | [TsgcSSEBeforeConnectEvent](../types/TsgcSSEBeforeConnectEvent.md) | `__property TsgcSSEBeforeConnectEvent OnBeforeConnect;` | Fires before every connection attempt with the HTTP client, to configure TLS, proxy and authentication. |

## Methods

Delphi

```pascal
procedure Open;
procedure Close;
```

C++Builder

```cpp
void __fastcall Open();
void __fastcall Close();
```

| Methods | Description |
| --- | --- |
| `Open` | Starts connecting to URL on a background thread. |
| `Close` | Stops the stream and the automatic reconnection. |

## Method details

### Open

Starts connecting to URL on a background thread.

```pascal
procedure Open;
```

```cpp
void __fastcall Open();
```

**Remarks**

Returns immediately. The connection runs on a background thread: OnBeforeConnect fires for every attempt, OnOpen fires when the server accepts the stream and OnEvent fires for every event. If `LastEventId` has a value, it is sent in the `Last-Event-ID` header of the first request too.

**Example**

```pascal
oSSE.URL := 'https://www.example.com/events';
oSSE.OnOpen := OnSSEOpen;
oSSE.OnEvent := OnSSEEvent;
oSSE.Open;
```

```cpp
oSSE->URL = "https://www.example.com/events";
oSSE->OnOpen = OnSSEOpen;
oSSE->OnEvent = OnSSEEvent;
oSSE->Open();
```

### Close

Stops the stream and the automatic reconnection.

```pascal
procedure Close;
```

```cpp
void __fastcall Close();
```

**Remarks**

Stops the background thread, cancels any pending reconnection and sets `ReadyState` to `sseClosed`. `LastEventId` keeps its value after `Close`, so it can be saved and restored later.

**Example**

```pascal
oSSE.Close;
```

```cpp
oSSE->Close();
```

