# TsgcHTTPServer_Tenancy - Example

From the shipped demo `24.REST\01.REST_Server\REST_Server\FRMRESTServer.cs`, trimmed to the parts that touch
`TsgcHTTPServer_Tenancy`. Open the demo for the whole program.

```csharp
using System;
using System.Collections.Generic;
using System.IO;
using System.Text;
using System.Windows.Forms;
using esegece.sgcWebSockets;

        private TsgcHTTPServer_Tenancy FTenancy;
        private void CreateRESTComponents()
        {
            FStats = new TsgcHTTPServerStats();
            FStats.OnStats += StatsEvent;

            FTenancy = new TsgcHTTPServer_Tenancy();
            FTenancy.OnResolveTenant += TenancyResolveTenant;

            FUsers = new TsgcHTTPServer_Users();
            FUsers.OnException += UsersException;

            FServer = new TsgcHTTPRESTServer();
            FServer.ServerStats = FStats;
            FServer.Tenancy = FTenancy;
            FServer.OnStartup += ServerStartup;
            FServer.OnShutdown += ServerShutdown;
            FServer.OnCommandGet += ServerCommandGet;
            FServer.OnCommandOther += ServerCommandOther;
            FServer.OnAuthentication += ServerAuthentication;
            // ... the user store is published on the server Authentication and
            // ... that is all the wiring HTTP Basic needs: the Basic gate resolves
            // ... the credentials against this store by itself, exactly as the
            // ... WebSocket handshake does. No OnAuthentication handler is
            // ... required for it.
            FServer.Authentication.Users = FUsers;

            // ... the plugin, attached to the REST server. Server is typed
            // ... TsgcWSComponent_Server and TsgcHTTPRESTServer descends from it
            // ... through TsgcHTTPServer -> TsgcHTTPServer_Base ->
            // ... TsgcWSServer_Indy_Base, so this single assignment is the whole
            // ... wiring: the server offers the plugin every HTTP request, after
            // ... the authentication gate and before OnCommandGet.
            FOpenAPI = new TsgcWSAPIServer_OpenAPI();
            FOpenAPI.OpenAPIOptions.Endpoint.BasePath = CS_DEMO_OPENAPI_BASEPATH;
            FOpenAPI.OpenAPIOptions.Endpoint.ServeSpec = true;
            FOpenAPI.OpenAPIOptions.Endpoint.ServeSwaggerUI = true;
            FOpenAPI.OnRequest = OpenAPIRequest;
            // ... parsed here, at startup, instead of leaving Endpoint.SpecFile to
            // ... the lazy load of the engine. See the comment on
            // ... CS_DEMO_OPENAPI_SPEC.
            FOpenAPI.LoadFromString(CS_DEMO_OPENAPI_SPEC);
            FOpenAPI.Server = FServer;
        }
```
