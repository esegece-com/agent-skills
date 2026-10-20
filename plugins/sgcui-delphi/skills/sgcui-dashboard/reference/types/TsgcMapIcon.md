# TsgcMapIcon

kind: class
unit: sgcMaps_Classes

## Properties

| Delphi | Type |
| --- | --- |
| `Version: Integer (read-only)` | `Integer` |

## Events

| Delphi | Type |
| --- | --- |
| `OnChange: TNotifyEvent` | `TNotifyEvent` |

## Methods

```pascal
procedure Assign(Source: TPersistent);
procedure LoadFromFile(const aFileName: string);
procedure LoadFromStream(aStream: TStream);
procedure SaveToStream(aStream: TStream);
procedure Clear;
function Empty: Boolean;
```

