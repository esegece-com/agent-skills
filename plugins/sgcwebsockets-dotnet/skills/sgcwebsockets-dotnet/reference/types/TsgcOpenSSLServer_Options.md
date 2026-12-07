# TsgcOpenSSLServer_Options

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

## Properties

| Property | Type |
| --- | --- |
| `TwsOpenSSLAPI APIVersion { get; set; }` | `TwsOpenSSLAPI` |
| `string CipherList { get; set; }` | `string` |
| `string CurveList { get; set; }` | `string` |
| `bool ECDHE { get; set; }` | `bool` |
| `TsgcSocketOpenSSL_LegacyProvider_Options LegacyProvider { get; set; }` | `TsgcSocketOpenSSL_LegacyProvider_Options` |
| `TwsOpenSSLLibPath LibPath { get; set; }` | `TwsOpenSSLLibPath` |
| `string LibPathCustom { get; set; }` | `string` |
| `TwsOpenSSLSymLinks UnixSymLinks { get; set; }` | `TwsOpenSSLSymLinks` |
| `TwsTLSVersions VersionMin { get; set; }` | [TwsTLSVersions](TwsTLSVersions.md) |

## Methods

| Method | Returns |
| --- | --- |
| `void Assign(TsgcSocketOpenSSL_Options aSource)` | `void` |

