# TsgcMapGeoIndexBuilder

unit: sgcMaps_OfflineGeocoder

Add `sgcMaps_OfflineGeocoder` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcMaps_OfflineGeocoder

**Registered and Trial editions only** (excluded from the Community edition; see Editions).

Builds the SQLite index that TsgcMapOfflineGeocoder searches, from a GeoNames dump downloaded from https://download.geonames.org/export/dump/: cities500.zip, cities1000.zip, allCountries.zip, a country file such as ES.zip, or the extracted .txt file. Needs Delphi XE7 or later (FireDAC SQLite).

The build runs in the calling thread. The GeoIndexBuilder tool in Tools\Maps wraps this component in a console application.

### Example: Building an index

```pascal
procedure TForm1.btnBuildIndexClick(Sender: TObject);
begin
  sgcMapGeoIndexBuilder1.InputFile := 'cities500.zip';
  sgcMapGeoIndexBuilder1.Admin1CodesFile := 'admin1CodesASCII.txt';
  sgcMapGeoIndexBuilder1.CountryInfoFile := 'countryInfo.txt';
  sgcMapGeoIndexBuilder1.DatabaseFile := 'geonames.db';
  sgcMapGeoIndexBuilder1.FeatureClasses := 'PA';
  sgcMapGeoIndexBuilder1.OnProgress := sgcMapGeoIndexBuilder1Progress;
  sgcMapGeoIndexBuilder1.Build;
  memoLog.Lines.Add(Format('%d places indexed in %d ms',
    [sgcMapGeoIndexBuilder1.PlacesWritten, sgcMapGeoIndexBuilder1.ElapsedMs]));
end;

procedure TForm1.sgcMapGeoIndexBuilder1Progress(Sender: TObject;
  aRowsRead, aPlacesWritten, aElapsedMs: Int64);
begin
  Caption := Format('%d rows read, %d places', [aRowsRead, aPlacesWritten]);
  Update;
end;
```

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `RowsRead: Int64 (read-only)` | `Int64` | `__property long long RowsRead /* read-only */;` | Statistics of the last build. Read only. |
| `PlacesWritten: Int64 (read-only)` | `Int64` | `__property long long PlacesWritten /* read-only */;` | Statistics of the last build. Read only. |
| `NamesWritten: Int64 (read-only)` | `Int64` | `__property long long NamesWritten /* read-only */;` | Statistics of the last build. Read only. |
| `ElapsedMs: Int64 (read-only)` | `Int64` | `__property long long ElapsedMs /* read-only */;` | Statistics of the last build. Read only. |
| `InputFile: string` | `string` | `__property UnicodeString InputFile;` | The GeoNames dump: the tab separated .txt file or a .zip that contains it. |
| `DatabaseFile: string` | `string` | `__property UnicodeString DatabaseFile;` | The SQLite file to create. An existing file is overwritten. |
| `Admin1CodesFile: string` | `string` | `__property UnicodeString Admin1CodesFile;` | Optional admin1CodesASCII.txt, for the names of the first level regions. |
| `CountryInfoFile: string` | `string` | `__property UnicodeString CountryInfoFile;` | Optional countryInfo.txt, for the country names. |
| `MinPopulation: Int64` | `Int64` | `__property long long MinPopulation;` | Populated places below this population are skipped. The other classes are not filtered. |
| `FeatureClasses: string` | `string` | `__property UnicodeString FeatureClasses;` | GeoNames feature classes to import: P populated places, A administrative areas, S spots, T terrain, L areas, H hydrography, R roads, U undersea, V vegetation. |
| `IncludeAlternateNames: Boolean` | `Boolean` | `__property bool IncludeAlternateNames;` | Indexes the alternate names up to 64 characters, such as short names and names in other languages. |
| `BatchSize: Integer` | `Integer` | `__property int BatchSize;` | Rows written per batch. |

## Events

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `OnProgress: TsgcMapGeoIndexProgressEvent` | [TsgcMapGeoIndexProgressEvent](../types/TsgcMapGeoIndexProgressEvent.md) | `__property TsgcMapGeoIndexProgressEvent OnProgress;` | Raised during the build with the rows read, the places written and the elapsed milliseconds. |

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

| Methods | Description |
| --- | --- |
| `Build` | Builds the index. |
| `RowsPerSecond` | Speed of the last build. |

## Method details

### Build

Builds the index.

```pascal
procedure Build;
```

```cpp
void __fastcall Build();
```

### RowsPerSecond

Speed of the last build.

```pascal
function RowsPerSecond: Double;
```

```cpp
double __fastcall RowsPerSecond();
```

