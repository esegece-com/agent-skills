# OfflineGeocoder

namespace: esegece.sgcMaps.Offline
assembly: esegece.sgcMaps.Offline
host: none (model, shared by every host)
delphi: TsgcMapOfflineGeocoder (unit sgcMaps_OfflineGeocoder)

Add `using esegece.sgcMaps.Offline;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcMaps_OfflineGeocoder

**Registered and Trial editions only** (excluded from the Community edition; see Editions).

Geocoding and reverse geocoding with no network connection, on a SQLite index built from the GeoNames dumps by TsgcMapGeoIndexBuilder. It uses the FireDAC SQLite driver, so it needs Delphi XE7 or later.

Forward searches accept a place name, a prefix and an optional country or region: 'Madrid', 'mostol', 'Toledo, US', 'Madrid ES' or 'Toledo, Ohio'. Results are ranked by exact match before prefix match, then by population, then by feature code (capital, then administrative seat, then other populated places). Reverse searches return the nearest places within 50 km, populated places first, each group sorted by distance.

Each component owns one SQLite connection and must be used from one thread at a time. To query the same index from several threads, create one component per thread; the file is opened read only.

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `bool Active { get; }` | `bool` | Opens or closes the index. |
| `string CountryCodes { get; set; }` | `string` | Comma separated ISO alpha-2 codes that restrict every search. |
| `string DatabaseFile { get; set; }` | `string` | The SQLite index file. |
| `string Language { get; set; }` | `string` | Language hint. The GeoNames dumps carry no language per alternate name, so the value is currently ignored. |
| `int MaxResults { get; set; }` | `int` | Maximum number of results. |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `void Close()` | `void` | Opens or closes the index. |
| `void Dispose()` | `void` | |
| `bool Geocode(string query, IList<GeocodingResult> results)` | `bool` | Forward search. True when at least one place was found. |
| `List<GeocodingResult> Geocode(string query)` | `List<GeocodingResult>` | Forward search. True when at least one place was found. |
| `void Open()` | `void` | Opens or closes the index. |
| `bool ReverseGeocode(double latitude, double longitude, IList<GeocodingResult> results)` | `bool` | The nearest places within 50 km. |
| `List<GeocodingResult> ReverseGeocode(double latitude, double longitude)` | `List<GeocodingResult>` | The nearest places within 50 km. |
| `string ReverseGeocodeCountry(double latitude, double longitude)` | `string` | ISO code of the country of the nearest place, empty when there is none within 50 km. |

