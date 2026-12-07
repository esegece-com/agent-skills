# TsgcAudioEncoderBase

kind: class
unit: sgcP2P_Codec_Types

## Properties

| Delphi | Type |
| --- | --- |
| `SampleRate: Integer` | `Integer` |
| `Channels: Integer` | `Integer` |
| `Bitrate: Integer` | `Integer` |
| `FrameDurationMs: Integer` | `Integer` |

## Methods

```pascal
class function CodecType: TsgcCodecType;
function Encode(const aPCM: TBytes; aSamplesPerChannel: Integer): TBytes;
procedure Reset;
```

