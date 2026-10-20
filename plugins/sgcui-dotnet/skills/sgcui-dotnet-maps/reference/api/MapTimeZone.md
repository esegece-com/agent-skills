# MapTimeZone

namespace: esegece.sgcMaps.Services
assembly: esegece.sgcMaps
host: none (model, shared by every host)
delphi: TsgcMapTimeZone (unit sgcMaps_TimeZone)

Add `using esegece.sgcMaps.Services;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `string ApiKey { get; set; }` | `string` |
| `string Language { get; set; }` | `string` |
| `string LastError { get; }` | `string` |
| `TimeZoneProvider Provider { get; set; }` | [TimeZoneProvider](../types/TimeZoneProvider.md) |
| `string Referer { get; set; }` | `string` |
| `int Timeout { get; set; }` | `int` |
| `string UserAgent { get; set; }` | `string` |

## Events

| Event | Handler |
| --- | --- |
| `Error` | `EventHandler<MapServiceErrorEventArgs>` |

## Methods

| Method | Returns |
| --- | --- |
| `string BuildUrl(double latitude, double longitude, DateTime utcTime)` | `string` |
| `void Dispose()` | `void` |
| `Task<MapTimeZoneInfo> GetTimeZoneAsync(double latitude, double longitude, DateTime? utcTime, CancellationToken cancellationToken)` | `Task<MapTimeZoneInfo>` |

