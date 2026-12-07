# TsgcJSON

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

## Overview

JSON parser and builder shipped with sgcWebSockets: read JSON text, walk objects and arrays, build documents and write them as text.

**TsgcJSON** is the JSON parser and builder of sgcWebSockets. More than 150 units of the library use it internally, for example the WAMP protocol, JWT and OAuth2, the AI and MCP components and the API clients, and applications can use it directly to read and write JSON. It works with every supported compiler, from Delphi 7 to the latest Delphi and C++Builder versions, so the same code can be shared by old and new projects.

A document is a list of pairs (or of elements when the root is an array). Every pair is a TsgcObjectJSON node with a **Name**, a **JSONType** and a **Value**. A node of type object or array holds a nested document in its **JSONObject** property, which gives access to the next level.

### Availability

The class is declared in the unit `sgcJSON`. On the Delphi desktop compilers the unit also declares the interfaces `IsgcJSON` and `IsgcObjectJSON`; with C++Builder and the NEXTGEN mobile compilers these two names are aliases of the classes `TsgcJSON` and `TsgcObjectJSON`. Code that declares its variables as `IsgcJSON` and `IsgcObjectJSON` compiles in both cases.

### Parse JSON text

Read loads a JSON text and replaces the current content. It never raises an exception for malformed text. ReadEx does the same and returns `True` when the text is valid JSON, and LastError tells why it failed. The root of the text must be an object or an array.

By default the parser is lenient. Set StrictMode to `True` to reject duplicate names, trailing commas, invalid escape sequences and text after the root value, and to discard the partial content when the parse fails.

### Read values by name

Node returns the pair with the given name, or `nil` when there is none, so check it with `Assigned` when the pair is optional. Names are case sensitive. The **Value** of a parsed node is a `Variant` that holds the text of the value, so convert numbers and booleans explicitly.

### Nested objects

A pair whose value is an object has **JSONType** `sgcJSONObject`. Its children are reached with **Node** on the node itself, which is a shortcut for **JSONObject.Node**.

Reading **Node**, **Item** or **JSONObject** of a node that holds a string, a number, a boolean or null turns that node into an empty object. When the structure is not known in advance, check **JSONType** first.

### Arrays

A pair whose value is an array has **JSONType** `sgcJSONList`. Walk its elements with **Count** and **Item**, the index is zero based. When the root of the text is an array, IsArray is `True` and the elements are read with Count and Item of the document.

### Value types

**JSONType** of a node returns a `TsgcJSONtype` value. **Value** depends on the type and on how the node was created:

| JSONType | Value after Read | Value after AddPair, AddObject or AddArray |
| --- | --- | --- |
| `sgcJSONString` | The text between the quotes. Escape sequences are kept as written unless **EscapeStrings** is `True`. | The string passed to **AddPair**. |
| `sgcJSONNumber` | The number as text, for example `'42'` or `'3.14'`, always with `.` as decimal separator. | The `Integer`, `Int64` or `Double` passed to **AddPair**. |
| `sgcJSONBoolean` | The text `'true'` or `'false'`. | The text `'true'` or `'false'`. |
| `sgcJSONNull` | The text `'null'`. | An empty string. |
| `sgcJSONObject` | The JSON text of the nested object. | The JSON text of the nested object. |
| `sgcJSONList` | The JSON text of the array. | The JSON text of the array. |
| `sgcJSONUndefined` | The type has not been set. Such a node is not written by **Text**. |  |

### Build JSON

AddPair adds a string, an `Integer`, an `Int64`, a `Double`, a `Boolean` or, with only a name, a null value. AddObject adds a nested object and AddArray adds an array. The three methods return the node of the pair. Add the children of an object or an array through the **JSONObject** of its node. **AddObject** and **AddArray** also accept a JSON text as initial content.

### Build arrays

Elements are added to the **JSONObject** of an array node with **AddPair** and **AddObject**. Every element needs a unique name, because adding a name that already exists replaces that element. The names are not written inside an array, so the index as text is a convenient choice. To build a document whose root is an array, set **IsArray** to `True` and add the elements to the document in the same way.

### Modify, clear and remove

Calling **AddPair**, **AddObject** or **AddArray** with a name that already exists at that level replaces the value and the type of the existing pair and returns it, the pair keeps its position. Assigning **Value** of a node changes the value but keeps its **JSONType**. Clear removes every pair of the document, and **Clear** of a node discards its nested object or array. TsgcJSON has no method that removes a single pair.

### Escaping strings

EscapeStrings is `False` by default. In that mode string values are read and written as they are, only control characters are escaped on output, so a value that contains a quote or a backslash must be escaped by the application. Set it to `True` to unescape the strings when reading and to escape quotes, backslashes, slashes and control characters when writing.

### Output

Text returns the document as compact JSON text, without spaces or line breaks. An empty document is written as `{}`, or `[]` when **IsArray** is `True`. Numbers are written with `.` as decimal separator whatever the locale of the application. SaveToFile writes the text to a file encoded as UTF-8.

### Lifetime and ownership

Create the document with `TsgcJSON.Create(nil)` and free it with `Free`, or get it with `GetJSONInstance` and release it with `FreeJSONInstance`. The interfaces are not reference counted in the usual way: an `IsgcJSON` variable that goes out of scope does not free the document, so always free it explicitly. When the document is freed while interface references to it still exist, the destruction is delayed until the last reference is released.

The nodes belong to the document. Never free a node returned by **Node**, **Item**, **AddPair**, **AddObject** or **AddArray**, and do not use it after **Clear**, **Read** or **ReadEx**, which discard the previous content.

### Helper functions

The unit `sgcJSON` also declares these functions:

| Declaration | Description |
| --- | --- |
| `function GetJSONInstance(aOwner: TComponent = nil): IsgcJSON;` | Creates a new document. Without an owner, the instance is kept in an internal list until **FreeJSONInstance** is called. With an owner, the owner frees it. |
| `procedure FreeJSONInstance(aInstance: IsgcJSON);` | Frees a document created by **GetJSONInstance**. |
| `procedure SetJSONClass(const aClass: TComponentClass);` | Sets the class created by **GetJSONInstance**, `TsgcJSON` by default. The class must implement `IsgcJSON`. Only available when `IsgcJSON` is an interface, otherwise it raises an exception. |
| `procedure sgcJSONToObject(const aJSON: IsgcJSON; aObject: TObject); overload;` `procedure sgcJSONToObject(const aText: String; aObject: TObject); overload;` | Copies the pairs of a document, or of a JSON text, to the published properties of `aObject` with the same name. Strings, integers, floats, booleans, enumerations and nested objects are supported, null values are skipped. |
| `procedure sgcObjectToJSON(aObject: TObject; const aJSON: IsgcJSON; aIncludePublic: Boolean; const aExclude: array of string); overload;` `function sgcObjectToJSON(aObject: TObject; aIncludePublic: Boolean = False): String; overload;` `function sgcObjectToJSON(aObject: TObject; aIncludePublic: Boolean; const aExclude: array of string): String; overload;` | Writes the published properties of `aObject` as pairs, to a document or as JSON text. With `aIncludePublic` the public properties are written too (Delphi 2010 and later). The names in `aExclude` are skipped. |

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `int Count { get; }` | `int` | Number of pairs or array elements at the first level of the document. |
| `bool EscapeStrings { get; set; }` | `bool` | Unescapes string values when reading and escapes them when writing. |
| `bool IsArray { get; set; }` | `bool` | True when the root of the document is an array. |
| `string LastError { get; }` | `string` | Reason of the failure of the last Read or ReadEx. |
| `bool StrictMode { get; set; }` | `bool` | Applies the strict JSON grammar when reading text. |
| `string Text { get; set; }` | `string` | The document as compact JSON text. |
| `bool Valid { get; }` | `bool` | True when the last Read or ReadEx parsed valid JSON. |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `IsgcObjectJSON AddArray(string aName, string aValue)` | [IsgcObjectJSON](IsgcObjectJSON.md) | Adds a pair whose value is a JSON array. |
| `IsgcObjectJSON AddObject(string aName, string aValue)` | [IsgcObjectJSON](IsgcObjectJSON.md) | Adds a pair whose value is a JSON object. |
| `IsgcObjectJSON AddPair(string aName, string aValue, bool aObjectAsString)` | [IsgcObjectJSON](IsgcObjectJSON.md) | Adds a string, number, boolean or null pair, or replaces the pair with the same name. |
| `IsgcObjectJSON AddPair(string aName, int aValue)` | [IsgcObjectJSON](IsgcObjectJSON.md) | Adds a string, number, boolean or null pair, or replaces the pair with the same name. |
| `IsgcObjectJSON AddPair(string aName, long aValue)` | [IsgcObjectJSON](IsgcObjectJSON.md) | Adds a string, number, boolean or null pair, or replaces the pair with the same name. |
| `IsgcObjectJSON AddPair(string aName, double aValue)` | [IsgcObjectJSON](IsgcObjectJSON.md) | Adds a string, number, boolean or null pair, or replaces the pair with the same name. |
| `IsgcObjectJSON AddPair(string aName, bool aValue)` | [IsgcObjectJSON](IsgcObjectJSON.md) | Adds a string, number, boolean or null pair, or replaces the pair with the same name. |
| `IsgcObjectJSON AddPair(string aName)` | [IsgcObjectJSON](IsgcObjectJSON.md) | Adds a string, number, boolean or null pair, or replaces the pair with the same name. |
| `void Clear()` | `void` | Removes every pair of the document. |
| `int GetCount()` | `int` | |
| `bool GetEscapeStrings()` | `bool` | |
| `bool GetIsArray()` | `bool` | |
| `IsgcObjectJSON GetItem(int i)` | [IsgcObjectJSON](IsgcObjectJSON.md) | |
| `string GetLastError()` | `string` | |
| `IsgcObjectJSON GetNode(string aName)` | [IsgcObjectJSON](IsgcObjectJSON.md) | |
| `bool GetStrictMode()` | `bool` | |
| `string GetText()` | `string` | |
| `bool GetValid()` | `bool` | |
| `IsgcObjectJSON Item(int i)` | [IsgcObjectJSON](IsgcObjectJSON.md) | Returns the pair or array element at a zero based index. |
| `IsgcObjectJSON Node(string aName)` | [IsgcObjectJSON](IsgcObjectJSON.md) | Returns the pair with the given name, or nil when there is none. |
| `void Read(string aText)` | `void` | Loads a JSON text and replaces the content of the document. |
| `bool ReadEx(string aText)` | `bool` | Loads a JSON text and returns True when it is valid JSON. |
| `void SaveToFile(string aFilename)` | `void` | Writes the JSON text of the document to a file encoded as UTF-8. |
| `void SetEscapeStrings(bool Value)` | `void` | |
| `void SetIsArray(bool Value)` | `void` | |
| `void SetItem(int i, IsgcObjectJSON aValue)` | `void` | |
| `void SetNode(string aName, IsgcObjectJSON aValue)` | `void` | |
| `void SetStrictMode(bool Value)` | `void` | |

## Method details

### AddArray

Adds a pair whose value is a JSON array.

```csharp
IsgcObjectJSON AddArray(string aName, string aValue);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aName` | `string` | Name of the pair. |
| `aValue` | `string` | Optional JSON text of an array, for example `[1,2,3]`, parsed as the initial elements. Empty creates an empty array. |

**Remarks**

Add the elements with **JSONObject.AddPair** and **JSONObject.AddObject** of the returned node. Every element needs a unique name, because adding a name that already exists replaces that element. The names are not written inside an array, so the index as text is a convenient choice.

When a pair with the same name already exists at this level, no pair is added: it becomes an array with the content of `aValue` and its node is returned.

### AddObject

Adds a pair whose value is a JSON object.

```csharp
IsgcObjectJSON AddObject(string aName, string aValue);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aName` | `string` | Name of the pair. |
| `aValue` | `string` | Optional JSON text of an object, parsed as the initial content of the nested object. Empty creates an empty object. |

**Remarks**

When a pair with the same name already exists at this level, no pair is added: it becomes an object with the content of `aValue` and its node is returned. Inside an array node, add objects with a unique name for every element, for example the index as text, because the names are not written inside an array.

### AddPair

Adds a string, number, boolean or null pair, or replaces the pair with the same name.

```csharp
IsgcObjectJSON AddPair(string aName, string aValue, bool aObjectAsString);
IsgcObjectJSON AddPair(string aName, int aValue);
IsgcObjectJSON AddPair(string aName, long aValue);
IsgcObjectJSON AddPair(string aName, double aValue);
IsgcObjectJSON AddPair(string aName, bool aValue);
IsgcObjectJSON AddPair(string aName);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aName` | `string` | Name of the pair. |
| `aValue` | `string` | Value of the pair. A `String` creates a string, an `Integer`, `Int64` or `Double` creates a number and a `Boolean` creates `true` or `false`. The overload without a value creates `null`. |
| `aObjectAsString` | `bool` | Only for string values. When `False`, a value that starts with `{` or `[` and is valid JSON is written without quotes, as an embedded object or array. When `True`, the value is always written as a quoted string. |

**Remarks**

The pair is added at the end of the document. When a pair with the same name already exists at this level, no pair is added: the value and the type of the existing pair are replaced, it keeps its position, and its node is returned.

A string that is embedded as an object or array keeps **JSONType** `sgcJSONString`. To add a nested object that can be read and extended with **Node** and **JSONObject**, use AddObject or AddArray. String values are escaped as described in EscapeStrings.

### Clear

Removes every pair of the document.

```csharp
void Clear();
```

**Remarks**

Frees every node of the document, nested objects and arrays included, so Count becomes 0 and Text returns `{}` or `[]`. Do not use the nodes obtained before the call. IsArray, StrictMode, EscapeStrings, Valid and LastError are not changed.

Read and ReadEx call it before parsing, so there is no need to clear a document before loading a new text. There is no method that removes a single pair.

### Read

Loads a JSON text and replaces the content of the document.

```csharp
void Read(string aText);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aText` | `string` | JSON text whose root is an object or an array. Spaces and line breaks before the root are allowed. |

**Remarks**

Calls ReadEx and ignores its result, so it never raises an exception for malformed text. Check Valid and LastError afterwards, or call **ReadEx** directly, when the text may be invalid. The previous content is discarded and IsArray is set from the root of the text.

### ReadEx

Loads a JSON text and returns True when it is valid JSON.

```csharp
bool ReadEx(string aText);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aText` | `string` | JSON text whose root is an object or an array. Spaces and line breaks before the root are allowed. |

**Remarks**

Discards the previous content, sets IsArray from the first character of the root and parses the text. It does not raise an exception for malformed text: when it returns `False`, LastError tells the reason.

By default the parser is lenient, and after a failure the document keeps the part that could be read. With StrictMode the strict JSON rules apply and a failed parse leaves the document empty. Objects and arrays nested deeper than 512 levels are rejected in both modes.

### SaveToFile

Writes the JSON text of the document to a file encoded as UTF-8.

```csharp
void SaveToFile(string aFilename);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aFilename` | `string` | Path of the file. It is created, or overwritten when it exists. |

**Remarks**

Writes the value of Text encoded as UTF-8, without a byte order mark. The method belongs to the class **TsgcJSON** and is not part of the `IsgcJSON` interface, so call it on a `TsgcJSON` variable. To load a file, read its content into a string and pass it to Read or ReadEx.

