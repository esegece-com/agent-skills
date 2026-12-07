# TsgcAudioDecoderBase

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

## Properties

| Property | Type |
| --- | --- |
| `int Channels { get; set; }` | `int` |
| `int SampleRate { get; set; }` | `int` |

## Methods

| Method | Returns |
| --- | --- |
| `TsgcCodecType CodecType()` | [TsgcCodecType](TsgcCodecType.md) |
| `byte[] Decode(byte[] aData)` | `byte[]` |
| `byte[] DecodePLC(int aSamplesPerChannel)` | `byte[]` |

