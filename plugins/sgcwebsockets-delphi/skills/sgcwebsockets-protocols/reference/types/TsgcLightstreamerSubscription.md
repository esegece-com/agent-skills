# TsgcLightstreamerSubscription

kind: class
unit: sgcLightstreamer_Classes

## Properties

| Delphi | Type |
| --- | --- |
| `SubscriptionId: Integer` | `Integer` |
| `Name: string` | `string` |
| `Group: string` | `string` |
| `Schema: string` | `string` |
| `Mode: TsgcLightstreamerMode` | [TsgcLightstreamerMode](./TsgcLightstreamerMode.md) |
| `DataAdapter: string` | `string` |
| `Selector: string` | `string` |
| `BufferSize: string` | `string` |
| `MaxFrequency: string` | `string` |
| `RequestedSnapshot: string` | `string` |
| `SnapshotReceived: Boolean` | `Boolean` |
| `Active: Boolean` | `Boolean` |
| `NumItems: Integer` | `Integer` |
| `NumFields: Integer` | `Integer` |
| `SnapshotCount: Integer (read-only)` | `Integer` |

## Methods

```pascal
procedure ClearSnapshots;
procedure SetItemSnapshot(aItemIndex: Integer; const aFields: TsgcLightstreamerStringArray);
function GetItemSnapshot(aItemIndex: Integer): TsgcLightstreamerStringArray;
```

