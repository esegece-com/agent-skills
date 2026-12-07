# TsgcWSHTTPSessionList

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

## Properties

| Property | Type |
| --- | --- |
| `int Count { get; }` | `int` |
| `Type SessionClass { get; set; }` | `Type` |
| `int SessionTimeout { get; set; }` | `int` |

## Events

| Event | Handler |
| --- | --- |
| `OnSessionEnd` | [TsgcWSHTTPSessionEvent](TsgcWSHTTPSessionEvent.md) |
| `OnSessionStart` | [TsgcWSHTTPSessionEvent](TsgcWSHTTPSessionEvent.md) |

## Methods

| Method | Returns |
| --- | --- |
| `void Add(TsgcWSHTTPSession aSession)` | `void` |
| `void Clear()` | `void` |
| `TsgcWSHTTPSession CreateSession(string aRemoteIP, string aSessionID)` | [TsgcWSHTTPSession](TsgcWSHTTPSession.md) |
| `TsgcWSHTTPSession CreateUniqueSession(string aRemoteIP)` | [TsgcWSHTTPSession](TsgcWSHTTPSession.md) |
| `void EndSession(TsgcWSHTTPSession aSession)` | `void` |
| `TsgcWSHTTPSession GetSession(string aSessionID, string aRemoteIP)` | [TsgcWSHTTPSession](TsgcWSHTTPSession.md) |
| `TsgcWSHTTPSession GetSession(string aSessionID)` | [TsgcWSHTTPSession](TsgcWSHTTPSession.md) |
| `void PurgeStaleSessions(bool aPurgeAll)` | `void` |
| `void RemoveSession(TsgcWSHTTPSession aSession)` | `void` |

