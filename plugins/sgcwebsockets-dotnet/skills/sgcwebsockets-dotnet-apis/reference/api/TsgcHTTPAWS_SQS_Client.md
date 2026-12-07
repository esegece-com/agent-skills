# TsgcHTTPAWS_SQS_Client

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcHTTP

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `TsgcHTTP_Amazon_AWS_Options AWSOptions { get; set; }` | [TsgcHTTP_Amazon_AWS_Options](../types/TsgcHTTP_Amazon_AWS_Options.md) |
| `string EndPoint { get; }` | `string` |
| `TsgcAWSLogFile LogFile { get; set; }` | [TsgcAWSLogFile](../types/TsgcAWSLogFile.md) |
| `int MaxChunkSize { get; set; }` | `int` |
| `long MaxResponseSize { get; set; }` | `long` |
| `bool NoInsecureRedirect { get; set; }` | `bool` |
| `bool RejectPublicSuffixCookies { get; set; }` | `bool` |
| `bool StripAuthOnCrossHostRedirect { get; set; }` | `bool` |
| `bool UseChunkedTransferEncoding { get; set; }` | `bool` |
| `bool UseExpect100Continue { get; set; }` | `bool` |

## Events

| Event | Handler |
| --- | --- |
| `OnSQSBeforeRequest` | [TsgcOnAWSSQSBeforeRequest](../types/TsgcOnAWSSQSBeforeRequest.md) |
| `OnSQSError` | [TsgcOnAWSSQSError](../types/TsgcOnAWSSQSError.md) |
| `OnSQSResponse` | [TsgcOnAWSSQSResponse](../types/TsgcOnAWSSQSResponse.md) |

## Methods

| Method | Returns |
| --- | --- |
| `bool AddPermission(string aQueueName, string aLabel, TsgcSQSPermissions aPermissions)` | `bool` |
| `bool ChangeMessageVisibility(string aQueueName, string aReceiptHandle, int VisibilityTimeout)` | `bool` |
| `bool ChangeMessageVisibilityBatch(string aQueueName, TsgcSQSChangeMessageVisibilityBatchRequests aRequests, ref List<string> aResponseIds)` | `bool` |
| `string CreateQueue(string aQueueName)` | `string` |
| `string CreateQueue(TsgcSQSCreateQueue aQueue)` | `string` |
| `bool DeleteMessage(string aQueueName, string aReceiptHandle)` | `bool` |
| `void DeleteMessageBatch(string aQueueName, TsgcSQSDeleteMessageBatchRequestItems aDeleteBatchItems)` | `void` |
| `bool DeleteQueue(string aQueueName)` | `bool` |
| `void Dispose()` | `void` |
| `bool GetQueueAttributes(string aQueueName, ref TsgcSQSAttributes Attributes)` | `bool` |
| `string GetQueueURL(string aQueueName)` | `string` |
| `bool GetURL(string aURL, ref string aResponse, ref string aError)` | `bool` |
| `bool ListDeadLetterSourceQueues(string aQueueName, List<string> aQueueURLs)` | `bool` |
| `bool ListQueueTags(string aQueueName, ref TsgcSQSTags Tags)` | `bool` |
| `bool ListQueues(ref List<string> Queues, string aQueueNamePrefix)` | `bool` |
| `bool PostURL(string aURL, MemoryStream aBody, ref Stream aResponse, ref string aError)` | `bool` |
| `bool PurgueQueue(string aQueueName)` | `bool` |
| `bool ReceiveMessage(string aQueueName, ref TsgcSQSReceiveMessageResponses aResponses)` | `bool` |
| `bool ReceiveMessage(string aQueueName, TsgcSQSReceiveMessageRequest aRequest, ref TsgcSQSReceiveMessageResponses aResponses)` | `bool` |
| `bool RemovePermission(string aQueueName, string aLabel)` | `bool` |
| `bool SendMessage(string aQueueName, string aMessageBody, int aDelaySeconds)` | `bool` |
| `bool SendMessage(string aQueueName, TsgcSQSSendMessageRequest aRequest, ref TsgcSQSSendMessageResponse aResponse)` | `bool` |
| `void SendMessageBatch(string aQueueName, TsgcSQSSendMessageRequests aRequests, ref TsgcSQSSendMessageResponses aResponses)` | `void` |
| `bool SetQueueAttributes(string aQueueName, TsgcSQSAttributes aAttributes)` | `bool` |
| `bool TagQueue(string aQueueName, TsgcSQSTags aTags)` | `bool` |
| `bool TagQueue(string aQueueName, string aKey, string aValue)` | `bool` |
| `bool UnTagQueue(string aQueueName, List<string> aTags)` | `bool` |
| `bool UnTagQueue(string aQueueName, string aKey)` | `bool` |

