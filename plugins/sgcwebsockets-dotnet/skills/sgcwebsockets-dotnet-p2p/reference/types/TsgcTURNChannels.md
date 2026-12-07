# TsgcTURNChannels

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

## Properties

| Property | Type |
| --- | --- |
| `int Count { get; }` | `int` |
| `int Lifetime { get; set; }` | `int` |
| `int MaxChannelID { get; set; }` | `int` |
| `int MinChannelID { get; set; }` | `int` |

## Methods

| Method | Returns |
| --- | --- |
| `void Clear()` | `void` |
| `TsgcTURNChannel CreateChannel(string aIPAddress, int aPort, int aChannelID)` | `TsgcTURNChannel` |
| `TsgcTURNChannel CreateUpdateChannel(string aIPAddress, int aPort, int aChannelID)` | `TsgcTURNChannel` |
| `bool DeleteChannel(int aChannelID)` | `bool` |
| `TsgcTURNChannel GetChannel(string aIPAddress, int aPort)` | `TsgcTURNChannel` |
| `TsgcTURNChannel GetChannel(int aChannelID)` | `TsgcTURNChannel` |
| `bool IsValidChannel(string aIPAddress, int aPort)` | `bool` |
| `List<TsgcTURNChannel> ToList()` | `List<TsgcTURNChannel>` |

