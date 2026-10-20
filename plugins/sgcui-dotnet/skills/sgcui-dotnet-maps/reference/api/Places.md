# Places

namespace: esegece.sgcMaps.Services
assembly: esegece.sgcMaps
host: none (model, shared by every host)
delphi: TsgcMapPlaces (unit sgcMaps_Places)

Add `using esegece.sgcMaps.Services;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `string ApiKey { get; set; }` | `string` |
| `double BiasLatitude { get; set; }` | `double` |
| `double BiasLongitude { get; set; }` | `double` |
| `double BiasRadius { get; set; }` | `double` |
| `bool HasBias { get; }` | `bool` |
| `string Language { get; set; }` | `string` |
| `string LastError { get; }` | `string` |
| `int MaxResults { get; set; }` | `int` |
| `string NominatimUrl { get; set; }` | `string` |
| `PlacesProvider Provider { get; set; }` | [PlacesProvider](../types/PlacesProvider.md) |
| `string Referer { get; set; }` | `string` |
| `string SessionToken { get; }` | `string` |
| `int Timeout { get; set; }` | `int` |
| `string UserAgent { get; set; }` | `string` |

## Events

| Event | Handler |
| --- | --- |
| `Error` | `EventHandler<MapServiceErrorEventArgs>` |

## Methods

| Method | Returns |
| --- | --- |
| `string BuildBody(string text)` | `string` |
| `string BuildRetrieveUrl(Place place)` | `string` |
| `string BuildUrl(string text)` | `string` |
| `void Dispose()` | `void` |
| `void NewSession()` | `void` |
| `Task<bool> RetrieveAsync(Place place, CancellationToken cancellationToken)` | `Task<bool>` |
| `Task<IReadOnlyList<Place>> SuggestAsync(string text, CancellationToken cancellationToken)` | `Task<IReadOnlyList<Place>>` |

