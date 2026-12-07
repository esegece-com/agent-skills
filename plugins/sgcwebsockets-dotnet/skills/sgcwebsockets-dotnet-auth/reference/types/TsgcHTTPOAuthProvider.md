# TsgcHTTPOAuthProvider

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

## Properties

| Property | Type |
| --- | --- |
| `string AuthorizeURL { get; set; }` | `string` |
| `string CallbackQuery { get; }` | `string` |
| `string CallbackURL { get; set; }` | `string` |
| `string ClientId { get; set; }` | `string` |
| `string ClientSecret { get; set; }` | `string` |
| `string ProviderName { get; set; }` | `string` |
| `string Scope { get; set; }` | `string` |
| `string TokenURL { get; set; }` | `string` |
| `string URL { get; set; }` | `string` |

## Methods

| Method | Returns |
| --- | --- |
| `bool DeleteProviderClient(string aName)` | `bool` |
| `object GetClient(string aName, bool aCreateIfNotExists)` | `object` |

