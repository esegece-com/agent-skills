# TsgcAMQP1Frame

kind: class
unit: sgcAMQP1_Classes

## Properties

| Delphi | Type |
| --- | --- |
| `Payload_ContentBody: TsgcAMQP1FramePayloadType_ContentBody` | [TsgcAMQP1FramePayloadType_ContentBody](./TsgcAMQP1FramePayloadType_ContentBody.md) |
| `Payload_ContentHeader: TsgcAMQP1FramePayloadType_ContentHeader` | [TsgcAMQP1FramePayloadType_ContentHeader](./TsgcAMQP1FramePayloadType_ContentHeader.md) |
| `Payload_HeartBeat: TsgcAMQP1FramePayloadType_HeartBeat` | [TsgcAMQP1FramePayloadType_HeartBeat](./TsgcAMQP1FramePayloadType_HeartBeat.md) |
| `Header: TsgcAMQP1Header` | [TsgcAMQP1Header](./TsgcAMQP1Header.md) |
| `ExtendedHeader: TsgcAMQP1ExtendedHeader` | [TsgcAMQP1ExtendedHeader](./TsgcAMQP1ExtendedHeader.md) |
| `Body: TsgcAMQP1FrameBody` | [TsgcAMQP1FrameBody](./TsgcAMQP1FrameBody.md) |
| `MaxSize: Integer` | `Integer` |
| `Async: Boolean` | `Boolean` |

## Methods

```pascal
function Write: TBytes;
function GetRemainingBytes: TBytes;
procedure Clear;
function Read(const aBytes: TsgcAMQP1ByteArray; aSize: Integer): Integer;
```

