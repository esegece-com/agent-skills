# OfflineGeocoder

namespace: esegece.sgcMaps.Offline
assembly: esegece.sgcMaps.Offline
host: none (model, shared by every host)
delphi: TsgcMapOfflineGeocoder (unit sgcMaps_OfflineGeocoder)

Add `using esegece.sgcMaps.Offline;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `bool Active { get; }` | `bool` |
| `string CountryCodes { get; set; }` | `string` |
| `string DatabaseFile { get; set; }` | `string` |
| `string Language { get; set; }` | `string` |
| `int MaxResults { get; set; }` | `int` |

## Methods

| Method | Returns |
| --- | --- |
| `void Close()` | `void` |
| `void Dispose()` | `void` |
| `bool Geocode(string query, IList<GeocodingResult> results)` | `bool` |
| `List<GeocodingResult> Geocode(string query)` | `List<GeocodingResult>` |
| `void Open()` | `void` |
| `bool ReverseGeocode(double latitude, double longitude, IList<GeocodingResult> results)` | `bool` |
| `List<GeocodingResult> ReverseGeocode(double latitude, double longitude)` | `List<GeocodingResult>` |
| `string ReverseGeocodeCountry(double latitude, double longitude)` | `string` |

