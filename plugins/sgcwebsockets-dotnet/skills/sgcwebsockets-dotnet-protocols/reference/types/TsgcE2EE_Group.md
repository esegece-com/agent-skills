# TsgcE2EE_Group

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

## Properties

| Property | Type |
| --- | --- |
| `string Admin { get; set; }` | `string` |
| `string GroupId { get; set; }` | `string` |
| `TsgcE2EE_Users Members { get; set; }` | [TsgcE2EE_Users](TsgcE2EE_Users.md) |

## Methods

| Method | Returns |
| --- | --- |
| `void AddMember(string aUserId, string aPublicKey, TsgcWSConnection aConnection, string aIdentityPublicKey, string aIdentitySignature)` | `void` |
| `bool HasMember(string aUserId)` | `bool` |
| `bool RemoveMember(string aUserId)` | `bool` |

