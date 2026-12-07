# TsgcSSLQUICClient_Options

kind: class
unit: sgcQUIC_Client

## Properties

| Delphi | Type |
| --- | --- |
| `ConnectTimeout: Cardinal` | `Cardinal` |
| `Mode: TsgcQUICSSLMode` | [TsgcQUICSSLMode](./TsgcQUICSSLMode.md) |
| `Password:  (read-only)` |  |
| `CertFile: String` | `String` |
| `KeyFile: String` | `String` |
| `OpenSSL_Options: TsgcOpenSSLClient_Options` | [TsgcOpenSSLClient_Options](./TsgcOpenSSLClient_Options.md) |
| `RootCertFile: string` | `string` |
| `VerifyCertificate: Boolean` | `Boolean` |
| `VerifyCertificate_Options: TsgcSSL_Verify_Certificate_Options` | [TsgcSSL_Verify_Certificate_Options](./TsgcSSL_Verify_Certificate_Options.md) |
| `VerifyDepth: Integer` | `Integer` |
| `Version: TwsTLSVersions` | [TwsTLSVersions](./TwsTLSVersions.md) |
| `IOHandler: TwsTLSIOHandler` | [TwsTLSIOHandler](./TwsTLSIOHandler.md) |

## Methods

```pascal
procedure Assign(aSource: TPersistent);
```

