# GeoIndexBuilder

namespace: esegece.sgcMaps.Offline
assembly: esegece.sgcMaps.Offline
host: none (model, shared by every host)
delphi: TsgcMapGeoIndexBuilder (unit sgcMaps_OfflineGeocoder)

Add `using esegece.sgcMaps.Offline;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Overview

**sgcMapsGeoIndexBuilder** (Tools\Maps\GeoIndexBuilder) builds the SQLite index of the offline geocoder from a GeoNames dump. It is a console wrapper of TsgcMapGeoIndexBuilder and needs Delphi XE7 or later, since it writes the index with FireDAC SQLite.

### Input data

The GeoNames dumps are free downloads from https://download.geonames.org/export/dump/:

- **cities500.zip**, **cities1000.zip**, **cities5000.zip** or **cities15000.zip**: the populated places of the world above that population.
- **XX.zip**, such as ES.zip: every feature of one country.
- **allCountries.zip**: every feature of the world.
- **admin1CodesASCII.txt** (optional): the names of the first level administrative areas, such as states and regions.
- **countryInfo.txt** (optional): the country names, used to qualify searches such as "Paris, France".

The tool reads the .zip file directly, or the extracted .txt file.

### Command line

| Parameter | Property | Meaning |
| --- | --- | --- |
| input | InputFile | The GeoNames dump, .zip or .txt. |
| output | DatabaseFile | The SQLite file to create. An existing file is overwritten. |
| --minpop N | MinPopulation | Skips the populated places (feature class P) below this population. The other feature classes are not filtered. |
| --admin1 file | Admin1CodesFile | The admin1CodesASCII.txt file. |
| --countryinfo file | CountryInfoFile | The countryInfo.txt file. |
| --classes | FeatureClasses | The GeoNames feature classes to import. The default is PA: populated places and administrative areas. The others are S (spots), T (terrain), L (areas), H (hydrography), R (roads), U (undersea) and V (vegetation). |
| --noalternates | IncludeAlternateNames | Leaves out the alternate names (short names and names in other languages), which makes the index smaller. |

### Output

The tool prints its progress, then the rows read, the places and names written, the time and the size of the index:

It exits with code 0 on success, 1 for wrong parameters and 2 when the build fails, after printing the error.

### Using the index

Deploy the .sqlite file with the application and open it with TsgcMapOfflineGeocoder by setting its DatabaseFile. The component then answers Geocode, ReverseGeocode and ReverseGeocodeCountry with no network connection. The application needs the FireDAC SQLite driver at run time, as described in Troubleshooting. Offline Geocoding Index explains the content of the index.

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

