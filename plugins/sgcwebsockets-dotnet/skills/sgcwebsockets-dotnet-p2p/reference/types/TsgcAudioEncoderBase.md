# TsgcAudioEncoderBase

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

## Properties

| Property | Type |
| --- | --- |
| `int Bitrate { get; set; }` | `int` |
| `int Channels { get; set; }` | `int` |
| `int FrameDurationMs { get; set; }` | `int` |
| `int SampleRate { get; set; }` | `int` |

## Methods

| Method | Returns |
| --- | --- |
| `TsgcCodecType CodecType()` | [TsgcCodecType](TsgcCodecType.md) |
| `byte[] Encode(byte[] aPCM, int aSamplesPerChannel)` | `byte[]` |
| `void Reset()` | `void` |

