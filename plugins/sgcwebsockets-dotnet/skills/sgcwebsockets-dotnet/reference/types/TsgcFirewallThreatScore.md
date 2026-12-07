# TsgcFirewallThreatScore

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

## Properties

| Property | Type |
| --- | --- |
| `int AutoBanThreshold { get; set; }` | `int` |
| `int DecayPerHour { get; set; }` | `int` |
| `bool Enabled { get; set; }` | `bool` |
| `int WeightBruteForce { get; set; }` | `int` |
| `int WeightCommandInjection { get; set; }` | `int` |
| `int WeightFlood { get; set; }` | `int` |
| `int WeightGeoIP { get; set; }` | `int` |
| `int WeightPathTraversal { get; set; }` | `int` |
| `int WeightPayloadSize { get; set; }` | `int` |
| `int WeightRateLimit { get; set; }` | `int` |
| `int WeightSQLInjection { get; set; }` | `int` |
| `int WeightXSS { get; set; }` | `int` |

## Methods

| Method | Returns |
| --- | --- |
| `void Assign(TsgcFirewallThreatScore aSource)` | `void` |

