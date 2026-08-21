# TsgcKafkaMessage

kind: class
unit: sgcKafka_Classes

## Properties

| Delphi | Type |
| --- | --- |
| `Topic: string` | `string` |
| `Partition: Integer` | `Integer` |
| `Offset: Int64` | `Int64` |
| `Key: TBytes` | `TBytes` |
| `Value: TBytes` | `TBytes` |
| `Timestamp: Int64` | `Int64` |

## Methods

```pascal
procedure SetKeyString(const aKey: string);
procedure SetValueString(const aValue: string);
function GetKeyString: string;
function GetValueString: string;
```

