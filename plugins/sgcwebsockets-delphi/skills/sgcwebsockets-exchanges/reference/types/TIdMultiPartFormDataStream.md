# TIdMultiPartFormDataStream

kind: class
unit: sgcIdMultipartFormData

## Properties

| Delphi | Type |
| --- | --- |
| `Boundary: string (read-only)` | `string` |
| `RequestContentType: string (read-only)` | `string` |

## Methods

```pascal
function AddFormField(const AFieldName, AFieldValue: string; const ACharset: string = ''; const AContentType: string = ''; const AFileName: string = ''): TIdFormDataField;
function AddFormField(const AFieldName, AContentType, ACharset: string; AFieldValue: TStream; const AFileName: string = ''): TIdFormDataField;
function AddObject(const AFieldName, AContentType, ACharset: string; AFileData: TObject; const AFileName: string = ''): TIdFormDataField;
function AddFile(const AFieldName, AFileName: String; const AContentType: string = ''): TIdFormDataField;
procedure Clear;
function Read(var VBuffer: array of Byte; AOffset, ACount: Longint): Longint;
function Write(const ABuffer: array of Byte; AOffset, ACount: Longint): Longint;
function Seek(const AOffset: Int64; AOrigin: TSeekOrigin): Int64;
function Read(var Buffer; Count: Longint): Longint;
function Write(const Buffer; Count: Longint): Longint;
function Seek(const Offset: Int64; Origin: TSeekOrigin): Int64;
function Seek(Offset: Longint; Origin: Word): Longint;
```

