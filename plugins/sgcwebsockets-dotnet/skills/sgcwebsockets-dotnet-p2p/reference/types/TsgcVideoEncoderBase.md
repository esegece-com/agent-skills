# TsgcVideoEncoderBase

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

## Properties

| Property | Type |
| --- | --- |
| `int Bitrate { get; set; }` | `int` |
| `int FrameRate { get; set; }` | `int` |
| `int Height { get; set; }` | `int` |
| `int Quality { get; set; }` | `int` |
| `int Width { get; set; }` | `int` |

## Methods

| Method | Returns |
| --- | --- |
| `TsgcCodecType CodecType()` | [TsgcCodecType](TsgcCodecType.md) |
| `byte[] Encode(TsgcVideoFrame aFrame, bool aForceKeyFrame)` | `byte[]` |
| `void RequestKeyFrame()` | `void` |

