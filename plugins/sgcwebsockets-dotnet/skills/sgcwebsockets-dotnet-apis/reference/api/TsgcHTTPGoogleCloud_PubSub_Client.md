# TsgcHTTPGoogleCloud_PubSub_Client

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcHTTP

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `TsgcHTTP_Google_Cloud_Options GoogleCloudOptions { get; set; }` | [TsgcHTTP_Google_Cloud_Options](../types/TsgcHTTP_Google_Cloud_Options.md) |
| `string LastError { get; }` | `string` |
| `TsgcGoogleCloudLogFile LogFile { get; set; }` | [TsgcGoogleCloudLogFile](../types/TsgcGoogleCloudLogFile.md) |
| `int MaxChunkSize { get; set; }` | `int` |
| `long MaxResponseSize { get; set; }` | `long` |
| `bool NoInsecureRedirect { get; set; }` | `bool` |
| `TwsNotifyEvent NotifyEvents { get; set; }` | [TwsNotifyEvent](../types/TwsNotifyEvent.md) |
| `bool QueueMessages { get; set; }` | `bool` |
| `int ReadTimeout { get; set; }` | `int` |
| `bool RejectPublicSuffixCookies { get; set; }` | `bool` |
| `bool StripAuthOnCrossHostRedirect { get; set; }` | `bool` |
| `TsgcHTTPTLS_Options TLSOptions { get; set; }` | [TsgcHTTPTLS_Options](../types/TsgcHTTPTLS_Options.md) |
| `bool UseChunkedTransferEncoding { get; set; }` | `bool` |
| `bool UseExpect100Continue { get; set; }` | `bool` |

## Events

| Event | Handler |
| --- | --- |
| `OnAuthToken` | [TsgcOnAuthToken](../types/TsgcOnAuthToken.md) |
| `OnAuthTokenError` | [TsgcOnAuthTokenError](../types/TsgcOnAuthTokenError.md) |
| `OnBinary` | [TsgcWSBinaryEvent](../types/TsgcWSBinaryEvent.md) |
| `OnConnect` | [TsgcWSConnectEvent](../types/TsgcWSConnectEvent.md) |
| `OnDisconnect` | [TsgcWSDisconnectEvent](../types/TsgcWSDisconnectEvent.md) |
| `OnError` | [TsgcWSErrorEvent](../types/esegece.sgcWebSockets.TsgcWSErrorEvent.md) |
| `OnException` | [TsgcExceptionEvent](../types/TsgcExceptionEvent.md) |
| `OnFragmented` | [TsgcWSFragmentedEvent](../types/TsgcWSFragmentedEvent.md) |
| `OnMessage` | [TsgcWSMessageEvent](../types/TsgcWSMessageEvent.md) |
| `OnQueueDrained` | [TsgcWSQueueDrainedEvent](../types/TsgcWSQueueDrainedEvent.md) |
| `OnSendBufferFull` | [TsgcWSSendBufferFullEvent](../types/TsgcWSSendBufferFullEvent.md) |

## Methods

| Method | Returns |
| --- | --- |
| `string Acknowledge(string aProject, string aSubscription, string aAckId)` | `string` |
| `void Clear()` | `void` |
| `string CreateSnapshot(string aProject, string aSnapshot, string aSubscription, List<string> aLabels)` | `string` |
| `string CreateSubscription(string aProject, string aSubscription, string aTopic, string aPushEndPoint, int aAckDeadlineSeconds, bool aRetainAckedMessages, string aMessageRetentionDuration, List<string> aLabels, string aExpirationPolicy, string aFilter, string aDeadLetterTopic, int aMaxDeliveryAttempts, string aMinBackoff, string aMaxBackoff, bool aEnableMessageOrdering, bool aDetached, bool aEnableExactlyOnceDelivery, string aTopicMessageRetentionDuration, string aBigQueryTable, bool aUseTopicSchema)` | `string` |
| `string CreateTopic(string aProject, string aTopic)` | `string` |
| `string DeleteSnapshot(string aProject, string aSnapshot)` | `string` |
| `string DeleteSubscripton(string aProject, string aSubscription)` | `string` |
| `string DeleteTopic(string aProject, string aTopic)` | `string` |
| `string DetachSubscription(string aProject, string aSubscription)` | `string` |
| `void Dispose()` | `void` |
| `string GetIamPolicy(string aResource)` | `string` |
| `string GetSubscription(string aProject, string aSubscription)` | `string` |
| `string GetTopic(string aProject, string aTopic)` | `string` |
| `string ListSnapshots(string aProject, int aPageSize, string aPageToken)` | `string` |
| `string ListSubscriptions(string aProject, int aPageSize, string aPageToken)` | `string` |
| `string ListTopicSnapshots(string aProject, string aTopic, int aPageSize, string aPageToken)` | `string` |
| `string ListTopicSubscriptions(string aProject, string aTopic, int aPageSize, string aPageToken)` | `string` |
| `string ListTopics(string aProject, int aPageSize, string aPageToken)` | `string` |
| `void LoadSettingsFromFile(string aFileName)` | `void` |
| `string ModifyAckDeadlineSubscription(string aProject, string aSubscription, List<string> aAckIds, int aAckDeadlineSeconds)` | `string` |
| `string ModifyPushConfigSubscription(string aProject, string aSubscription, string aPushEndPoint, List<string> aAttributes, string aServiceAccountEmail, string aAudience)` | `string` |
| `string PatchSubscription(string aProject, string aSubscription, string aBody, string aUpdateMask)` | `string` |
| `string PatchTopic(string aProject, string aTopic, string aBody, string aUpdateMask)` | `string` |
| `string Publish(string aProject, string aTopic, string aMessage, List<string> aAttributes, string aOrderingKey)` | `string` |
| `string Pull(string aProject, string aSubscription, int aMaxMessages)` | `string` |
| `void QueueClear()` | `void` |
| `bool RefreshToken(string aToken)` | `bool` |
| `string Seek(string aProject, string aSubscription, string aTimeUTC, string aSnapshot)` | `string` |
| `string SetIamPolicy(string aResource)` | `string` |
| `void SetNotifyEvents(TwsNotifyEvent Value)` | `void` |
| `string TestIamPermissions(string aResource, List<string> aPermissions)` | `string` |

