# TsgcWebAuthnValidateAttestationStatement

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

## Properties

| Property | Type |
| --- | --- |
| `string AttestationCACertificates { get; set; }` | `string` |
| `string AttestationCertificate { get; set; }` | `string` |
| `string AttestationGuid { get; set; }` | `string` |
| `string AttestationRootCertificates { get; set; }` | `string` |
| `TsgcWebAuthnAttestationType AttestationType { get; set; }` | `TsgcWebAuthnAttestationType` |
| `TsgcWebAuthnAuthenticatorAttestationTypes AttestationTypes { get; set; }` | `TsgcWebAuthnAuthenticatorAttestationTypes` |
| `TsgcWebAuthnAttestationStamentFormat Fmt { get; set; }` | `TsgcWebAuthnAttestationStamentFormat` |

## Methods

| Method | Returns |
| --- | --- |
| `string GetBase64URLFromPEM(string aFileName)` | `string` |

