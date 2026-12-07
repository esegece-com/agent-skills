# Geocoder

namespace: esegece.sgcMaps.Services
assembly: esegece.sgcMaps
host: none (model, shared by every host)
delphi: TsgcMapGeocoder (unit sgcMaps_Geocoding)

Add `using esegece.sgcMaps.Services;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcMaps_Geocoding

Turns an address or a place name into coordinates (geocoding), and coordinates into an address (reverse geocoding).

The component descends from TsgcMapService and inherits **ApiKey**, **Language**, **Timeout**, **UserAgent**, **Referer**, **LastError** and **OnError**. It needs Delphi XE8 or later. The synchronous methods never raise: they return False and set LastError. The asynchronous methods raise their events in the main thread.

### Providers

| Provider | Service | Key |
| --- | --- | --- |
| mgpNominatim | Nominatim (OpenStreetMap). The default. NominatimURL points to a self-hosted instance. | No |
| mgpGoogle | Google Geocoding API | Yes |
| mgpHere | HERE Geocoding and Search | Yes |
| mgpAzure | Azure Maps Search | Yes |
| mgpMapBox | Mapbox Geocoding | Yes |
| mgpOpenRouteService | OpenRouteService Geocode | Yes |
| mgpGeoApify | Geoapify Geocoding | Yes |

### Results

Each result is a TsgcMapGeocodingResult with **Latitude**, **Longitude**, **DisplayName**, **Street**, **HouseNumber**, **PostalCode**, **City**, **State**, **Country**, **CountryCode** (ISO alpha-2 when the provider returns it, alpha-3 for HERE), **Confidence** (0 to 1, 0 when unknown) and the bounding box **BoundsNorth**, **BoundsSouth**, **BoundsEast** and **BoundsWest** (see HasBounds). The same result classes are used by TsgcMapOfflineGeocoder.

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `string ApiKey { get; set; }` | `string` | |
| `string CountryCodes { get; set; }` | `string` | Comma separated country filter with ISO 3166-1 alpha-2 codes ('es,fr'). HERE expects alpha-3 codes ('ESP,FRA') and Azure ignores it. |
| `string Language { get; set; }` | `string` | |
| `string LastError { get; }` | `string` | |
| `int MaxResults { get; set; }` | `int` | Maximum number of results. |
| `string NominatimUrl { get; set; }` | `string` | Base URL of the Nominatim server. |
| `GeocodingProvider Provider { get; set; }` | [GeocodingProvider](../types/GeocodingProvider.md) | The geocoding service. |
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
| `string BuildReverseUrl(double latitude, double longitude)` | `string` | The request URL for the current provider, useful for logging and tests. |
| `string BuildUrl(string query)` | `string` | The request URL for the current provider, useful for logging and tests. |
| `void Dispose()` | `void` | |
| `Task<IReadOnlyList<GeocodingResult>> GeocodeAsync(string query, CancellationToken cancellationToken)` | `Task<IReadOnlyList<GeocodingResult>>` | Asynchronous Geocode. The results arrive in OnGeocodeResult. |
| `Task<IReadOnlyList<GeocodingResult>> ReverseGeocodeAsync(double latitude, double longitude, CancellationToken cancellationToken)` | `Task<IReadOnlyList<GeocodingResult>>` | Asynchronous ReverseGeocode. The results arrive in OnGeocodeResult. |

