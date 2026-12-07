# TsgcICE_CandidatePair

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

## Properties

| Property | Type |
| --- | --- |
| `uint ConsentRequest { get; set; }` | `uint` |
| `uint ConsentResponse { get; set; }` | `uint` |
| `TsgcICEControlRole ControlRole { get; set; }` | `TsgcICEControlRole` |
| `string ID { get; set; }` | `string` |
| `TsgcICE_Candidate Local { get; set; }` | `TsgcICE_Candidate` |
| `bool Nominated { get; set; }` | `bool` |
| `long Priority { get; set; }` | `long` |
| `TsgcICE_Candidate Remote { get; set; }` | `TsgcICE_Candidate` |
| `TsgcICECandidatePairState State { get; set; }` | `TsgcICECandidatePairState` |
| `bool ValidPair { get; set; }` | `bool` |

## Methods

| Method | Returns |
| --- | --- |
| `void ComputePriority()` | `void` |

