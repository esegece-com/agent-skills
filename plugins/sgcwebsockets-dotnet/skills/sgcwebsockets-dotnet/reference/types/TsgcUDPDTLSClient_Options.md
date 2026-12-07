# TsgcUDPDTLSClient_Options

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

## Properties

| Property | Type |
| --- | --- |
| `string CertFile { get; set; }` | `string` |
| `uint ConnectTimeout { get; set; }` | `uint` |
| `string KeyFile { get; set; }` | `string` |
| `TwsDTLSMode Mode { get; set; }` | [TwsDTLSMode](TwsDTLSMode.md) |
| `TsgcOpenSSLClient_Options OpenSSL_Options { get; set; }` | [TsgcOpenSSLClient_Options](TsgcOpenSSLClient_Options.md) |
| `string Password { get; set; }` | `string` |
| `string RootCertFile { get; set; }` | `string` |
| `bool VerifyCertificate { get; set; }` | `bool` |
| `TsgcSSL_Verify_Certificate_Options VerifyCertificate_Options { get; set; }` | [TsgcSSL_Verify_Certificate_Options](TsgcSSL_Verify_Certificate_Options.md) |
| `int VerifyDepth { get; set; }` | `int` |
| `TwsDTLSVersions Version { get; set; }` | [TwsDTLSVersions](TwsDTLSVersions.md) |

## Methods

| Method | Returns |
| --- | --- |
| `void Assign(TsgcUDPDTLS_Options aSource)` | `void` |

