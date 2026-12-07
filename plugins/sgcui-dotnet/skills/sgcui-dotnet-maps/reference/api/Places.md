# Places

namespace: esegece.sgcMaps.Services
assembly: esegece.sgcMaps
host: none (model, shared by every host)
delphi: TsgcMapPlaces (unit sgcMaps_Places)

Add `using esegece.sgcMaps.Services;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcMaps_Places

Place autocomplete: suggestions for the text the user is typing, typically shown in a list under a search box.

The component descends from TsgcMapService and inherits **ApiKey**, **Language**, **Timeout**, **UserAgent**, **Referer**, **LastError** and **OnError**. It needs Delphi XE8 or later. The synchronous methods never raise: they return False and set LastError. The asynchronous methods raise their events in the main thread.

### Providers

| Provider | Service | Key |
| --- | --- | --- |
| mplPhoton | Photon (komoot). The default. It accepts only the languages de, en and fr; any other Language is not sent. | No |
| mplNominatim | Nominatim. Throttled to one request per second, so do not use the public server for keystroke autocomplete. | No |
| mplGoogle | Google Places API (New). Suggestions have no coordinates: call Retrieve. | Yes |
| mplHere | HERE Autosuggest | Yes |
| mplMapBox | Mapbox Search Box API. Suggestions have no coordinates: call Retrieve. | Yes |
| mplGeoApify | Geoapify Autocomplete | Yes |

### Results

Each suggestion is a TsgcMapPlace with **Id** (the identifier of the provider, used by Retrieve), **Name**, **Address**, **Latitude**, **Longitude**, **HasCoordinates**, **Category** and **Distance** (meters from the bias position, -1 when unknown).

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `string ApiKey { get; set; }` | `string` | |
| `double BiasLatitude { get; set; }` | `double` | Results near this position are preferred and get their Distance filled. Not used when both are 0. |
| `double BiasLongitude { get; set; }` | `double` | Results near this position are preferred and get their Distance filled. Not used when both are 0. |
| `double BiasRadius { get; set; }` | `double` | Radius around the bias position, in meters. 0 means no radius. Used by Google, HERE and Nominatim. |
| `bool HasBias { get; }` | `bool` | |
| `string Language { get; set; }` | `string` | |
| `string LastError { get; }` | `string` | |
| `int MaxResults { get; set; }` | `int` | Maximum number of suggestions. |
| `string NominatimUrl { get; set; }` | `string` | Base URL of the Nominatim server. |
| `PlacesProvider Provider { get; set; }` | [PlacesProvider](../types/PlacesProvider.md) | The autocomplete service. |
| `string Referer { get; set; }` | `string` | |
| `string SessionToken { get; }` | `string` | Token of the current search session. Public. |
| `int Timeout { get; set; }` | `int` | |
| `string UserAgent { get; set; }` | `string` | |

## Events

| Event | Handler | Description |
| --- | --- | --- |
| `Error` | `EventHandler<MapServiceErrorEventArgs>` | |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `string BuildBody(string text)` | `string` | |
| `string BuildRetrieveUrl(Place place)` | `string` | |
| `string BuildUrl(string text)` | `string` | |
| `void Dispose()` | `void` | |
| `void NewSession()` | `void` | Starts a new search session with a new SessionToken. |
| `Task<bool> RetrieveAsync(Place place, CancellationToken cancellationToken)` | `Task<bool>` | |
| `Task<IReadOnlyList<Place>> SuggestAsync(string text, CancellationToken cancellationToken)` | `Task<IReadOnlyList<Place>>` | Asynchronous Suggest. The suggestions arrive in OnSuggestResult. |

