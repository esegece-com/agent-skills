# TsgcGRPCClient - Example

From the shipped demo `21.GRPC\11.Speech_to_Text\Speech_to_Text\FRMGRPCSpeech.cs`, trimmed to the parts that touch
`TsgcGRPCClient`. Open the demo for the whole program.

```csharp
using System;
using System.Windows.Forms;
using esegece.sgcWebSockets;

        private TsgcGRPCClient FGRPCClient;
        private TsgcGRPCClient GetGRPCClient()
        {
            if (FGRPCClient == null)
            {
                FGRPCClient = new TsgcGRPCClient();
                FGRPCClient.Client = GetHTTP2Client();
                FGRPCClient.OnGRPCConnect += OnGRPCConnectEvent;
                FGRPCClient.OnGRPCDisconnect += OnGRPCDisconnectEvent;
                FGRPCClient.OnGRPCResponse += OnGRPCResponseEvent;
                FGRPCClient.OnGRPCError += OnGRPCErrorEvent;
                FGRPCClient.OnGRPCException += OnGRPCExceptionEvent;
                FGRPCClient.OnGRPCBeforeRequest += OnGRPCBeforeRequestEvent;
                FGRPCClient.ChannelOptions.ContentType = TsgcGRPCContentType.grpcProto;
                FGRPCClient.ChannelOptions.Compression = TsgcGRPCCompression.grpcNoCompression;
            }

            return FGRPCClient;
        }
```
