# TsgcTURNAllocationPermissions

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

## Properties

| Property | Type |
| --- | --- |
| `int Count { get; }` | `int` |
| `int Lifetime { get; set; }` | `int` |

## Methods

| Method | Returns |
| --- | --- |
| `void Clear()` | `void` |
| `void CreateUpdatePermission(string aIPAddress)` | `void` |
| `bool DeletePermission(string aIPAddress)` | `bool` |
| `bool IsValidPermission(string aIPAddress)` | `bool` |
| `List<TsgcTURNAllocationPermission> ToList()` | `List<TsgcTURNAllocationPermission>` |
| `bool UpdatePermission(string aIPAddress)` | `bool` |

