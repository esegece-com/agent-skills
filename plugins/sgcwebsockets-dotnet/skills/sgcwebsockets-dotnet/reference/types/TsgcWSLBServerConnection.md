# TsgcWSLBServerConnection

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

## Properties

| Property | Type |
| --- | --- |
| `TsgcThreadListBindings Bindings { get; }` | `TsgcThreadListBindings` |
| `TsgcThreadListClientList ClientList { get; }` | `TsgcThreadListClientList` |
| `TsgcWSConnection Connection { get; set; }` | [TsgcWSConnection](TsgcWSConnection.md) |
| `TsgcWSLoadBalancerServerData Data { get; }` | `TsgcWSLoadBalancerServerData` |
| `bool Ready { get; set; }` | `bool` |

## Methods

| Method | Returns |
| --- | --- |
| `void AddBinding(TsgcWSLoadBalancerServerBinding aBinding)` | `void` |
| `void AddClient(TsgcWSLoadBalancerClientConnection aConnection)` | `void` |
| `void DeleteClient(TsgcWSLoadBalancerClientConnection aConnection)` | `void` |

