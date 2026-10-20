# TsgcMapGeoIndexBuilder

unit: sgcMaps_OfflineGeocoder

Add `sgcMaps_OfflineGeocoder` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `RowsRead: Int64 (read-only)` | `Int64` | `__property long long RowsRead /* read-only */;` |
| `PlacesWritten: Int64 (read-only)` | `Int64` | `__property long long PlacesWritten /* read-only */;` |
| `NamesWritten: Int64 (read-only)` | `Int64` | `__property long long NamesWritten /* read-only */;` |
| `ElapsedMs: Int64 (read-only)` | `Int64` | `__property long long ElapsedMs /* read-only */;` |
| `InputFile: string` | `string` | `__property UnicodeString InputFile;` |
| `DatabaseFile: string` | `string` | `__property UnicodeString DatabaseFile;` |
| `Admin1CodesFile: string` | `string` | `__property UnicodeString Admin1CodesFile;` |
| `CountryInfoFile: string` | `string` | `__property UnicodeString CountryInfoFile;` |
| `MinPopulation: Int64` | `Int64` | `__property long long MinPopulation;` |
| `FeatureClasses: string` | `string` | `__property UnicodeString FeatureClasses;` |
| `IncludeAlternateNames: Boolean` | `Boolean` | `__property bool IncludeAlternateNames;` |
| `BatchSize: Integer` | `Integer` | `__property int BatchSize;` |

## Events

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `OnProgress: TsgcMapGeoIndexProgressEvent` | [TsgcMapGeoIndexProgressEvent](../types/TsgcMapGeoIndexProgressEvent.md) | `__property TsgcMapGeoIndexProgressEvent OnProgress;` |

## Methods

Delphi

```pascal
procedure Build;
function RowsPerSecond: Double;
```

C++Builder

```cpp
void __fastcall Build();
double __fastcall RowsPerSecond();
```

