# TsgcAMQP1ByteArray

kind: class
unit: sgcAMQP1_Classes

## Properties

| Delphi | Type |
| --- | --- |
| `Offset: Integer (read-only)` | `Integer` |
| `Size: Integer` | `Integer` |
| `Remaining: Integer (read-only)` | `Integer` |
| `Bytes: TBytes (read-only)` | `TBytes` |

## Methods

```pascal
function ReadUByte: Byte;
function ReadByteType: ShortInt;
function ReadUInt64: UInt64;
function ReadUInt32: Cardinal;
function ReadUShort: Word;
function ReadUInt8: Byte;
function ReadUInt(const aDataType: TsgcAMQP1DataType): Cardinal;
function ReadULong(const aDataType: TsgcAMQP1DataType): UInt64;
function ReadShort: SmallInt;
function ReadInt32: Integer;
function ReadInt64: Int64;
function ReadInt(const aDataType: TsgcAMQP1DataType): Integer;
function ReadLong(const aDataType: TsgcAMQP1DataType): Int64;
function ReadSymbol(const aDataType: TsgcAMQP1DataType): string;
function ReadString(const aDataType: TsgcAMQP1DataType): string;
function ReadFloat: single;
function ReadDouble: double;
function ReadDecimal(const aDataType: TsgcAMQP1DataType): string;
function ReadTimestamp(const aDataType: TsgcAMQP1DataType): TDateTime;
function ReadUUID: string;
function ReadBoolean(const aDataType: TsgcAMQP1DataType): Boolean;
procedure ReadArray(const aDataType: TsgcAMQP1DataType; const aList: TsgcAMQP1DescribedListFields);
function ReadMap(const aDataType: TsgcAMQP1DataType): string;
function ReadBinary(const aDataType: TsgcAMQP1DataType): TBytes;
function ReadObject(const aDataType: TsgcAMQP1DataType): string;
function ReadDescriptorClass: TsgcAMQP1DescriptorClass;
function ReadDescribedList(const aObject: TsgcAMQP1DescribedList = nil): TsgcAMQP1DescribedList;
procedure ReadList(const aDataType: TsgcAMQP1DataType; const aList: TStringList);
procedure WriteUByte(aValue: Byte; aHeader: Boolean = False);
procedure WriteByteType(aValue: ShortInt);
procedure _WriteUInt8(aValue: Byte);
procedure _WriteUInt16(aValue: Word);
procedure _WriteUInt32(aValue: Cardinal);
procedure WriteUInt8(aValue: Byte);
procedure WriteUInt16(aValue: Word; aMandatory: Boolean = False);
procedure WriteUInt32(aValue: Cardinal; aMandatory: Boolean = False);
procedure WriteUInt(aValue: Cardinal; aSmallEncoding: Boolean; aMandatory: Boolean = False);
procedure _WriteInt8(aValue: Byte);
procedure _WriteInt32(aValue: Integer);
procedure WriteInt8(aValue: Byte);
procedure WriteInt32(aValue: Cardinal; aMandatory: Boolean = False);
procedure WriteInt(aValue: Integer; aSmallEncoding: Boolean; aMandatory: Boolean = False);
procedure _WriteInt64(aValue: Int64);
procedure WriteLong(aValue: Int64);
procedure _WriteULong(aValue: Cardinal);
procedure _WriteSmallULong(aValue: Byte);
procedure WriteULong(aValue: Cardinal; aSmallEncoding: Boolean; aMandatory: Boolean = False);
procedure WriteULong(aValue: Cardinal);
procedure WriteSmallULong(aValue: Byte);
procedure WriteSymbol(const aValue: string; aSmallEncoding: Boolean; aMandatory: Boolean = False);
procedure WriteString(const aValue: string; aSmallEncoding: Boolean; aMandatory: Boolean = False);
procedure WriteFloat(aValue: single);
procedure WriteDouble(aValue: double);
procedure WriteDecimal(const aValue: TBytes);
procedure WriteTimestamp(aValue: TDateTime; aMandatory: Boolean = False);
procedure WriteUUID(const aValue: string);
procedure WriteBoolean(aValue, aSmallEncoding: Boolean; aMandatory: Boolean = False);
procedure WriteBinary(const aValue: TBytes; aSmallEncoding: Boolean; aMandatory: Boolean = False);
procedure WriteMap(const aValue: string; aSmallEncoding: Boolean; aMandatory: Boolean = False);
procedure WriteDescribedList(const aValue: string);
procedure WriteArray(const aValue: TsgcAMQP1DescribedListFields);
function PeekByte: Byte;
function ReadByte: Byte;
function ReadRemainingBytes: TBytes;
function ReadBytes(aLength: Int64): TBytes;
procedure WriteByte(aValue: Byte);
procedure WriteBytes(aValue: TBytes);
procedure InsertBytes(aValue: TBytes);
procedure Clear;
function HasData: Boolean;
function HasData(const aSize: Int64): Boolean;
procedure Seek(aOffset: Integer);
procedure ValidateRead;
procedure ValidateRead(const aSize: Int64);
function ReadUInt16: Int64;
function ReadVariableLengthInteger: Int64;
function ReadQUICInteger(aLength: Integer = 0): Int64;
procedure WriteVariableLengthInteger(aValue: Int64);
```

