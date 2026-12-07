# TsgcOIDCJWKS

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

## Overview

Thread safe cache of the signing keys (JWKS) of an OpenID Connect issuer.

## Properties

| Property | Type |
| --- | --- |
| `int Count { get; }` | `int` |
| `string JWKSURL { get; set; }` | `string` |
| `int RefetchInterval { get; set; }` | `int` |
| `TsgcHTTPTLS_Options TLSOptions { get; set; }` | [TsgcHTTPTLS_Options](TsgcHTTPTLS_Options.md) |

## Methods

| Method | Returns |
| --- | --- |
| `void Clear()` | `void` |
| `int FetchFromURL(string aURL)` | `int` |
| `bool FindKey(string aKid, string aAlg, out string aPEM)` | `bool` |
| `bool GetKeyPEM(string aKid, string aAlg, out string aPEM, out string aError)` | `bool` |
| `int LoadFromJSON(string aJSON)` | `int` |

