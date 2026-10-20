# GeoIndexBuilder

namespace: esegece.sgcMaps.Offline
assembly: esegece.sgcMaps.Offline
host: none (model, shared by every host)
delphi: TsgcMapGeoIndexBuilder (unit sgcMaps_OfflineGeocoder)

Add `using esegece.sgcMaps.Offline;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `string Admin1CodesFile { get; set; }` | `string` |
| `int BatchSize { get; set; }` | `int` |
| `string CountryInfoFile { get; set; }` | `string` |
| `string DatabaseFile { get; set; }` | `string` |
| `long ElapsedMs { get; }` | `long` |
| `string FeatureClasses { get; set; }` | `string` |
| `bool IncludeAlternateNames { get; set; }` | `bool` |
| `string InputFile { get; set; }` | `string` |
| `long MinPopulation { get; set; }` | `long` |
| `long NamesWritten { get; }` | `long` |
| `long PlacesWritten { get; }` | `long` |
| `double RowsPerSecond { get; }` | `double` |
| `long RowsRead { get; }` | `long` |

## Events

| Event | Handler |
| --- | --- |
| `Progress` | [GeoIndexProgressHandler](../types/GeoIndexProgressHandler.md) |

## Methods

| Method | Returns |
| --- | --- |
| `void Build()` | `void` |

