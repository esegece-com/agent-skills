# TsgcAudioDecoderBase

kind: class
unit: sgcP2P_Codec_Types

## Properties

| Delphi | Type |
| --- | --- |
| `SampleRate: Integer` | `Integer` |
| `Channels: Integer` | `Integer` |

## Methods

```pascal
class function CodecType: TsgcCodecType;
function Decode(const aData: TBytes): TBytes;
function DecodePLC(aSamplesPerChannel: Integer): TBytes;
```

