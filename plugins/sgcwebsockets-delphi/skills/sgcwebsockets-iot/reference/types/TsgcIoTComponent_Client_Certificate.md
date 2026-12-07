# TsgcIoTComponent_Client_Certificate

kind: class
unit: sgcIoT_Client

## Properties

| Delphi | Type |
| --- | --- |
| `Enabled: Boolean` | `Boolean` |
| `CertFile: String` | `String` |
| `KeyFile: String` | `String` |
| `Password:  (read-only)` |  |
| `IOHandler: TwsTLSIOHandler` | [TwsTLSIOHandler](./TwsTLSIOHandler.md) |
| `NativeTLS_Options: TsgcSocketNativeTLS_Options` | [TsgcSocketNativeTLS_Options](./TsgcSocketNativeTLS_Options.md) |
| `OpenSSL_Options: TsgcOpenSSLClient_Options` | [TsgcOpenSSLClient_Options](./TsgcOpenSSLClient_Options.md) |
| `SChannel_Options: TsgcSChannelClient_Options` | [TsgcSChannelClient_Options](./TsgcSChannelClient_Options.md) |
| `Version: TwsTLSVersions` | [TwsTLSVersions](./TwsTLSVersions.md) |

## Methods

```pascal
procedure Assign(aSource: TPersistent);
```

