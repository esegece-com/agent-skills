# TsgcPlannerICalSubscription

namespace: esegece.sgcPlanner
assembly: esegece.sgcPlanner.sgcWebSockets
host: none (model, shared by every host)
delphi: TsgcPlannerICalSubscription (unit sgcPlannerWS_ICal)

Add `using esegece.sgcPlanner;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `bool Active { get; set; }` | `bool` |
| `bool Busy { get; }` | `bool` |
| `TsgcPlannerData Data { get; set; }` | `TsgcPlannerData` |
| `TsgcHTTP1Client HTTPClient { get; }` | `TsgcHTTP1Client` |
| `string IdPrefix { get; set; }` | `string` |
| `DateTime LastRefreshTime { get; }` | `DateTime` |
| `int MaxSize { get; set; }` | `int` |
| `EventHandler OnBeforeRefresh { get; set; }` | `EventHandler` |
| `TsgcPlannerWSErrorEvent OnError { get; set; }` | [TsgcPlannerWSErrorEvent](../types/TsgcPlannerWSErrorEvent.md) |
| `TsgcPlannerICalWarningEvent OnImportWarning { get; set; }` | [TsgcPlannerICalWarningEvent](../types/TsgcPlannerICalWarningEvent.md) |
| `TsgcPlannerICalRefreshedEvent OnRefreshed { get; set; }` | [TsgcPlannerICalRefreshedEvent](../types/TsgcPlannerICalRefreshedEvent.md) |
| `int RefreshInterval { get; set; }` | `int` |
| `TsgcHTTPTLS_Options TLSOptions { get; set; }` | `TsgcHTTPTLS_Options` |
| `string URL { get; set; }` | `string` |

## Methods

| Method | Returns |
| --- | --- |
| `void Dispose()` | `void` |
| `bool IsSubscriptionItem(TsgcPlannerItem aItem)` | `bool` |
| `bool Refresh()` | `bool` |
| `bool RefreshAsync()` | `bool` |

