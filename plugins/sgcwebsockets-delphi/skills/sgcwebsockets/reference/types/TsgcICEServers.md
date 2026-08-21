# TsgcICEServers

kind: class
unit: sgcP2P_ICE_Client

## Properties

| Delphi | Type |
| --- | --- |
| `Items[Index[Index: Integer]: TsgcICEServer_Item` | [TsgcICEServer_Item](./TsgcICEServer_Item.md) |

## Methods

```pascal
function Add: TsgcICEServer_Item;
function AddURL(const aURL: string; const aUsername: string = ''; const aCredential: string = ''): TsgcICEServer_Item;
function AddServer(aServerType: TsgcICEServerType; const aHost: string; aPort: Integer; const aUsername: string = ''; const aCredential: string = ''): TsgcICEServer_Item;
```

