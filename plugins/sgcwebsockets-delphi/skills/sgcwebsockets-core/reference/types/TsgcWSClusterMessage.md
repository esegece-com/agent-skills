# TsgcWSClusterMessage

kind: class
unit: sgcWebSocket_Cluster_Classes

## Properties

| Delphi | Type |
| --- | --- |
| `Id: String` | `String` |
| `NodeId: String` | `String` |
| `Channel: String` | `String` |
| `Text: String` | `String` |
| `Exclude: String` | `String` |
| `Include: String` | `String` |
| `Protocol: String` | `String` |
| `Kind: TsgcWSClusterMsgKind` | [TsgcWSClusterMsgKind](./TsgcWSClusterMsgKind.md) |
| `Queue: Integer` | `Integer` |

## Methods

```pascal
procedure Clear;
procedure Assign(const aSource: TsgcWSClusterMessage);
function ToJSON: string;
procedure FromJSON(const aJSON: string);
```

