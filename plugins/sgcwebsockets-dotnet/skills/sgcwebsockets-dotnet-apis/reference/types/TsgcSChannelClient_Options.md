# TsgcSChannelClient_Options

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

## Properties

| Property | Type |
| --- | --- |
| `string CertHash { get; set; }` | `string` |
| `TsgcSChannelCertStoreName CertStoreName { get; set; }` | `TsgcSChannelCertStoreName` |
| `TsgcSChannelCertStorePath CertStorePath { get; set; }` | `TsgcSChannelCertStorePath` |
| `string CipherList { get; set; }` | `string` |
| `TsgcSChannelRevocation_Options Revocation { get; set; }` | `TsgcSChannelRevocation_Options` |
| `bool UseLegacyCredentials { get; set; }` | `bool` |
| `bool UseStrongCrypto { get; set; }` | `bool` |
| `TwsTLSVersions VersionMin { get; set; }` | [TwsTLSVersions](TwsTLSVersions.md) |

## Methods

| Method | Returns |
| --- | --- |
| `void Assign(TsgcSocketSChannel_Options aSource)` | `void` |

