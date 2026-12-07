# MapTimeZone

namespace: esegece.sgcMaps.Services
assembly: esegece.sgcMaps
host: none (model, shared by every host)
delphi: TsgcMapTimeZone (unit sgcMaps_TimeZone)

Add `using esegece.sgcMaps.Services;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcMaps_TimeZone

Returns the time zone of a coordinate: its IANA identifier, the offset from UTC and the local time.

The component descends from TsgcMapService and inherits **ApiKey**, **Language**, **Timeout**, **UserAgent**, **Referer**, **LastError** and **OnError**. It needs Delphi XE8 or later. The synchronous methods never raise: they return False and set LastError. The asynchronous methods raise their events in the main thread.

### Providers

| Provider | Service | Key |
| --- | --- | --- |
| mtzTimeAPI | TimeAPI (timeapi.io). The default. | No |
| mtzGeoNames | GeoNames. ApiKey is the GeoNames user name. | User name |
| mtzGoogle | Google Time Zone API | Yes |
| mtzAzure | Azure Maps Timezone | Yes |

The optional **aUtcTime** parameter (0 means now) is honored by Google and Azure. TimeAPI and GeoNames always answer for the current time.

### Results

TsgcMapTimeZoneInfo has **TimeZoneId** ('Europe/Madrid'), **Name** (the display name when the provider returns one, otherwise the TimeZoneId), **UtcOffsetSeconds** (standard plus daylight saving), **DstOffsetSeconds** (the daylight saving part), **IsDst** and **LocalTime** (ISO 8601 without offset).

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `string ApiKey { get; set; }` | `string` | |
| `string Language { get; set; }` | `string` | |
| `string LastError { get; }` | `string` | |
| `TimeZoneProvider Provider { get; set; }` | [TimeZoneProvider](../types/TimeZoneProvider.md) | The time zone service. |
| `string Referer { get; set; }` | `string` | |
| `int Timeout { get; set; }` | `int` | |
| `string UserAgent { get; set; }` | `string` | |

## Events

| Event | Handler | Description |
| --- | --- | --- |
| `Error` | `EventHandler<MapServiceErrorEventArgs>` | |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `string BuildUrl(double latitude, double longitude, DateTime utcTime)` | `string` | |
| `void Dispose()` | `void` | |
| `Task<MapTimeZoneInfo> GetTimeZoneAsync(double latitude, double longitude, DateTime? utcTime, CancellationToken cancellationToken)` | `Task<MapTimeZoneInfo>` | Asynchronous GetTimeZone. The answer arrives in OnTimeZoneResult. |

