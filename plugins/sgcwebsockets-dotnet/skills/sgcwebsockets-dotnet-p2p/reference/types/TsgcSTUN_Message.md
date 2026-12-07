# TsgcSTUN_Message

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

## Properties

| Property | Type |
| --- | --- |
| `TsgcSTUN_AttributeList Attributes { get; set; }` | `TsgcSTUN_AttributeList` |
| `TsgcStunCredentials Credentials { get; set; }` | `TsgcStunCredentials` |
| `TsgcStunFingerprintState Fingerprint { get; set; }` | `TsgcStunFingerprintState` |
| `TsgcSTUN_Header Header { get; set; }` | `TsgcSTUN_Header` |
| `TsgcStunMessageIntegrityState MessageIntegrity { get; set; }` | `TsgcStunMessageIntegrityState` |
| `TsgcStunMessageIntegrityState MessageIntegritySHA256 { get; set; }` | `TsgcStunMessageIntegrityState` |
| `TsgcStunMessageType MessageType { get; set; }` | `TsgcStunMessageType` |
| `string Nonce { get; set; }` | `string` |
| `string Password { get; set; }` | `string` |
| `string Realm { get; set; }` | `string` |
| `string Username { get; set; }` | `string` |

## Events

| Event | Handler |
| --- | --- |
| `OnICERequestMessageIntegrityPassword` | `TsgcICERequestMessageIntegrityPasswordEvent` |
| `OnICEValidateMessageIntegrity` | `TsgcICEValidateMessageIntegrityEvent` |
| `OnRequestMessageIntegrityKey` | `TsgcSTUNRequestMessageIntegrityKeyEvent` |
| `OnRequestMessageIntegrityPassword` | `TsgcSTUNRequestMessageIntegrityPasswordEvent` |

## Methods

| Method | Returns |
| --- | --- |
| `void Read(byte[] aBytes)` | `void` |
| `byte[] Write()` | `byte[]` |

