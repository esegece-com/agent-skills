# ITileSource

namespace: esegece.sgcMaps
assembly: esegece.sgcMaps

## Properties

| Property | Type |
| --- | --- |
| `bool IsOpen { get; }` | `bool` |
| `string LastError { get; }` | `string` |
| `string Path { get; set; }` | `string` |

## Methods

| Method | Returns |
| --- | --- |
| `void Close()` | `void` |
| `byte[] GetTile(int zoom, int x, int y)` | `byte[]` |
| `void Open()` | `void` |

