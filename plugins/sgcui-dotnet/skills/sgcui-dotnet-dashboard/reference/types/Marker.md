# Marker

namespace: esegece.sgcMaps
assembly: esegece.sgcMaps

## Properties

| Property | Type |
| --- | --- |
| `double AnchorX { get; set; }` | `double` |
| `double AnchorY { get; set; }` | `double` |
| `uint Color { get; set; }` | `uint` |
| `string Data { get; set; }` | `string` |
| `bool Draggable { get; set; }` | `bool` |
| `byte[] Icon { get; set; }` | `byte[]` |
| `double Latitude { get; set; }` | `double` |
| `double Longitude { get; set; }` | `double` |
| `string PopupText { get; set; }` | `string` |
| `int Tag { get; set; }` | `int` |
| `string TooltipText { get; set; }` | `string` |
| `bool Visible { get; set; }` | `bool` |

## Events

| Event | Handler |
| --- | --- |
| `Changed` | `EventHandler` |

## Methods

| Method | Returns |
| --- | --- |
| `void Assign(MapItem source)` | `void` |
| `void LoadIconFromFile(string fileName)` | `void` |
| `void LoadIconFromStream(Stream stream)` | `void` |

