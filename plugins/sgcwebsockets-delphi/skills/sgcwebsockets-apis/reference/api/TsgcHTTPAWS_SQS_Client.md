# TsgcHTTPAWS_SQS_Client

unit: sgcHTTP
Edition: Standard

Add `sgcHTTP` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `AWSOptions: TsgcHTTP_Amazon_AWS_Options` | [TsgcHTTP_Amazon_AWS_Options](../types/TsgcHTTP_Amazon_AWS_Options.md) | `__property TsgcHTTP_Amazon_AWS_Options * AWSOptions;` |
| `LogFile: TsgcAWSLogFile` | [TsgcAWSLogFile](../types/TsgcAWSLogFile.md) | `__property TsgcAWSLogFile * LogFile;` |
| `TLSOptions: TsgcHTTPTLS_Options` | [TsgcHTTPTLS_Options](../types/TsgcHTTPTLS_Options.md) | `__property TsgcHTTPTLS_Options * TLSOptions;` |
| `Version: String (read-only)` | `String` | `__property UnicodeString Version /* read-only */;` |
| `StripAuthOnCrossHostRedirect: Boolean` | `Boolean` | `__property bool StripAuthOnCrossHostRedirect;` |
| `NoInsecureRedirect: Boolean` | `Boolean` | `__property bool NoInsecureRedirect;` |
| `MaxChunkSize: Integer` | `Integer` | `__property int MaxChunkSize;` |
| `RejectPublicSuffixCookies: Boolean` | `Boolean` | `__property bool RejectPublicSuffixCookies;` |
| `UseExpect100Continue: Boolean` | `Boolean` | `__property bool UseExpect100Continue;` |
| `UseChunkedTransferEncoding: Boolean` | `Boolean` | `__property bool UseChunkedTransferEncoding;` |
| `MaxResponseSize: Int64` | `Int64` | `__property long long MaxResponseSize;` |
| `EndPoint: String (read-only)` | `String` | `__property UnicodeString EndPoint /* read-only */;` |

## Events

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `OnSQSBeforeRequest: TsgcOnAWSSQSBeforeRequest` | [TsgcOnAWSSQSBeforeRequest](../types/TsgcOnAWSSQSBeforeRequest.md) | `__property TsgcOnAWSSQSBeforeRequest OnSQSBeforeRequest;` |
| `OnSQSResponse: TsgcOnAWSSQSResponse` | [TsgcOnAWSSQSResponse](../types/TsgcOnAWSSQSResponse.md) | `__property TsgcOnAWSSQSResponse OnSQSResponse;` |
| `OnSQSError: TsgcOnAWSSQSError` | [TsgcOnAWSSQSError](../types/TsgcOnAWSSQSError.md) | `__property TsgcOnAWSSQSError OnSQSError;` |

## Methods

Delphi

```pascal
procedure SendMessageBatch(const aQueueName: String; aRequests: TsgcSQSSendMessageRequests; var aResponses: TsgcSQSSendMessageResponses);
function ReceiveMessage(const aQueueName: String; var aResponses: TsgcSQSReceiveMessageResponses): Boolean;
function ReceiveMessage(const aQueueName: String; const aRequest: TsgcSQSReceiveMessageRequest; var aResponses: TsgcSQSReceiveMessageResponses): Boolean;
function ChangeMessageVisibility(const aQueueName, aReceiptHandle: String; VisibilityTimeout: Integer): Boolean;
function ChangeMessageVisibilityBatch(const aQueueName: String; const aRequests: TsgcSQSChangeMessageVisibilityBatchRequests; var aResponseIds: TStringList): Boolean;
function DeleteMessage(const aQueueName, aReceiptHandle: String): Boolean;
procedure DeleteMessageBatch(const aQueueName: String; aDeleteBatchItems: TsgcSQSDeleteMessageBatchRequestItems);
function GetQueueURL(const aQueueName: String): String;
function CreateQueue(const aQueueName: String): string;
function CreateQueue(const aQueue: TsgcSQSCreateQueue): string;
function DeleteQueue(const aQueueName: String): Boolean;
function ListQueues(var Queues: TStringList; const aQueueNamePrefix: String = ''): Boolean;
function ListQueueTags(const aQueueName: String; var Tags: TsgcSQSTags): Boolean;
function GetQueueAttributes(const aQueueName: String; var Attributes: TsgcSQSAttributes): Boolean;
function SetQueueAttributes(const aQueueName: String; const aAttributes: TsgcSQSAttributes): Boolean;
function PurgueQueue(const aQueueName: String): Boolean;
function TagQueue(const aQueueName: String; aTags: TsgcSQSTags): Boolean;
function TagQueue(const aQueueName: String; aKey, aValue: String): Boolean;
function UnTagQueue(const aQueueName: String; aTags: TStringList): Boolean;
function UnTagQueue(const aQueueName: String; aKey: String): Boolean;
function AddPermission(const aQueueName, aLabel: String; const aPermissions: TsgcSQSPermissions): Boolean;
function RemovePermission(const aQueueName, aLabel: String): Boolean;
function ListDeadLetterSourceQueues(const aQueueName: String; aQueueURLs: TStringList): Boolean;
function GetURL(const aURL: String; var aResponse, aError: String): Boolean;
function PostURL(const aURL: String; const aBody: TStringStream; var aResponse: TStream; var aError: String): Boolean;
```

C++Builder

```cpp
void __fastcall SendMessageBatch(const UnicodeString aQueueName, TsgcSQSSendMessageRequests * aRequests, TsgcSQSSendMessageResponses * &aResponses);
bool __fastcall ReceiveMessage(const UnicodeString aQueueName, TsgcSQSReceiveMessageResponses * &aResponses);
bool __fastcall ReceiveMessage(const UnicodeString aQueueName, TsgcSQSReceiveMessageRequest * const aRequest, TsgcSQSReceiveMessageResponses * &aResponses);
bool __fastcall ChangeMessageVisibility(const UnicodeString aQueueName, const UnicodeString aReceiptHandle, int VisibilityTimeout);
bool __fastcall ChangeMessageVisibilityBatch(const UnicodeString aQueueName, TsgcSQSChangeMessageVisibilityBatchRequests * const aRequests, TStringList * &aResponseIds);
bool __fastcall DeleteMessage(const UnicodeString aQueueName, const UnicodeString aReceiptHandle);
void __fastcall DeleteMessageBatch(const UnicodeString aQueueName, TsgcSQSDeleteMessageBatchRequestItems * aDeleteBatchItems);
UnicodeString __fastcall GetQueueURL(const UnicodeString aQueueName);
UnicodeString __fastcall CreateQueue(const UnicodeString aQueueName);
UnicodeString __fastcall CreateQueue(TsgcSQSCreateQueue * const aQueue);
bool __fastcall DeleteQueue(const UnicodeString aQueueName);
bool __fastcall ListQueues(TStringList * &Queues, const UnicodeString aQueueNamePrefix = '');
bool __fastcall ListQueueTags(const UnicodeString aQueueName, TsgcSQSTags * &Tags);
bool __fastcall GetQueueAttributes(const UnicodeString aQueueName, TsgcSQSAttributes * &Attributes);
bool __fastcall SetQueueAttributes(const UnicodeString aQueueName, TsgcSQSAttributes * const aAttributes);
bool __fastcall PurgueQueue(const UnicodeString aQueueName);
bool __fastcall TagQueue(const UnicodeString aQueueName, TsgcSQSTags * aTags);
bool __fastcall TagQueue(const UnicodeString aQueueName, UnicodeString aKey, UnicodeString aValue);
bool __fastcall UnTagQueue(const UnicodeString aQueueName, TStringList * aTags);
bool __fastcall UnTagQueue(const UnicodeString aQueueName, UnicodeString aKey);
bool __fastcall AddPermission(const UnicodeString aQueueName, const UnicodeString aLabel, TsgcSQSPermissions * const aPermissions);
bool __fastcall RemovePermission(const UnicodeString aQueueName, const UnicodeString aLabel);
bool __fastcall ListDeadLetterSourceQueues(const UnicodeString aQueueName, TStringList * aQueueURLs);
bool __fastcall GetURL(const UnicodeString aURL, UnicodeString &aResponse, UnicodeString &aError);
bool __fastcall PostURL(const UnicodeString aURL, TStringStream * const aBody, TStream * &aResponse, UnicodeString &aError);
```

