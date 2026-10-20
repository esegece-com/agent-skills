# Geocoder

namespace: esegece.sgcMaps.Services
assembly: esegece.sgcMaps
host: none (model, shared by every host)
delphi: TsgcMapGeocoder (unit sgcMaps_Geocoding)

Add `using esegece.sgcMaps.Services;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `string ApiKey { get; set; }` | `string` |
| `string CountryCodes { get; set; }` | `string` |
| `string Language { get; set; }` | `string` |
| `string LastError { get; }` | `string` |
| `int MaxResults { get; set; }` | `int` |
| `string NominatimUrl { get; set; }` | `string` |
| `GeocodingProvider Provider { get; set; }` | [GeocodingProvider](../types/GeocodingProvider.md) |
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
| `string BuildReverseUrl(double latitude, double longitude)` | `string` |
| `string BuildUrl(string query)` | `string` |
| `void Dispose()` | `void` |
| `Task<IReadOnlyList<GeocodingResult>> GeocodeAsync(string query, CancellationToken cancellationToken)` | `Task<IReadOnlyList<GeocodingResult>>` |
| `Task<IReadOnlyList<GeocodingResult>> ReverseGeocodeAsync(double latitude, double longitude, CancellationToken cancellationToken)` | `Task<IReadOnlyList<GeocodingResult>>` |

