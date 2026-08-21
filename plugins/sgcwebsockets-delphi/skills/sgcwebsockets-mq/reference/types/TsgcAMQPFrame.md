# TsgcAMQPFrame

kind: class
unit: sgcAMQP_Classes

## Properties

| Delphi | Type |
| --- | --- |
| `Payload_ContentBody: TsgcAMQPFramePayloadType_ContentBody` | [TsgcAMQPFramePayloadType_ContentBody](./TsgcAMQPFramePayloadType_ContentBody.md) |
| `Payload_ContentHeader: TsgcAMQPFramePayloadType_ContentHeader` | [TsgcAMQPFramePayloadType_ContentHeader](./TsgcAMQPFramePayloadType_ContentHeader.md) |
| `Payload_HeartBeat: TsgcAMQPFramePayloadType_HeartBeat` | [TsgcAMQPFramePayloadType_HeartBeat](./TsgcAMQPFramePayloadType_HeartBeat.md) |
| `Payload_Method: TsgcAMQPFramePayloadType_Method` | [TsgcAMQPFramePayloadType_Method](./TsgcAMQPFramePayloadType_Method.md) |
| `Header: TsgcAMQPHeader` | [TsgcAMQPHeader](./TsgcAMQPHeader.md) |
| `Payload: TsgcAMQPPayload` | [TsgcAMQPPayload](./TsgcAMQPPayload.md) |
| `MaxSize: Integer` | `Integer` |

## Events

| Delphi | Type |
| --- | --- |
| `OnReadFrame: TNotifyEvent` | `TNotifyEvent` |

## Methods

```pascal
function Write: TBytes;
procedure Clear;
function Read(const aBytes: TBytes; aOffset: Integer = 0): Integer;
```

