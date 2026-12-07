# TsgcVideoEncoderBase

kind: class
unit: sgcP2P_Codec_Types

## Properties

| Delphi | Type |
| --- | --- |
| `Width: Integer` | `Integer` |
| `Height: Integer` | `Integer` |
| `Bitrate: Integer` | `Integer` |
| `FrameRate: Integer` | `Integer` |
| `Quality: Integer` | `Integer` |

## Methods

```pascal
class function CodecType: TsgcCodecType;
function Encode(const aFrame: TsgcVideoFrame; aForceKeyFrame: Boolean = False): TBytes;
procedure RequestKeyFrame;
```

