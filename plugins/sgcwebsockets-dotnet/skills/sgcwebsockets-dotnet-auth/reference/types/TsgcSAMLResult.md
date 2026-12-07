# TsgcSAMLResult

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

## Overview

Result of the validation of a SAML response: authenticated user, attributes and error message.

## Properties

| Property | Type |
| --- | --- |
| `string AssertionID { get; }` | `string` |
| `List<string> AttributeFriendlyNames { get; }` | `List<string>` |
| `List<string> Attributes { get; }` | `List<string>` |
| `string AuthnInstant { get; }` | `string` |
| `string ErrorMessage { get; }` | `string` |
| `string InResponseTo { get; }` | `string` |
| `string Issuer { get; }` | `string` |
| `string NameID { get; }` | `string` |
| `string NameIDFormat { get; }` | `string` |
| `string RelayState { get; }` | `string` |
| `string SessionIndex { get; }` | `string` |
| `string StatusCode { get; }` | `string` |

## Methods

| Method | Returns |
| --- | --- |
| `void Clear()` | `void` |

