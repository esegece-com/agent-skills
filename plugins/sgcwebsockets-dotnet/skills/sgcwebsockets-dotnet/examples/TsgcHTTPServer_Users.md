# TsgcHTTPServer_Users - Example

From the shipped demo `24.REST\01.REST_Server\REST_Server\FRMRESTServer.cs`, trimmed to the parts that touch
`TsgcHTTPServer_Users`. Open the demo for the whole program.

```csharp
using System;
using System.Collections.Generic;
using System.IO;
using System.Text;
using System.Windows.Forms;
using esegece.sgcWebSockets;

        private TsgcHTTPServer_Users FUsers;
        private void btnReloadFresh_Click(object sender, EventArgs e)
        {
            // ... a brand new component, with no shared state at all, reads the
            // ... file the running store wrote. Hashing.Salt is a pepper and is
            // ... left empty on both sides: had the running store set one, this
            // ... instance would have to set exactly the same value or every
            // ... password would be rejected here.
            TsgcHTTPServer_Users oFresh = new TsgcHTTPServer_Users();
            try
            {
                oFresh.Storage.StorageType = TsgcUserStorageType.ustFile;
                oFresh.Storage.FileName = FStoreFileName;
                oFresh.Storage.EncryptAtRest = true;
                oFresh.Storage.EncryptionKey = FEncryptionKey;
                oFresh.Hashing.Salt = "";
                try
                {
                    oFresh.LoadFromFile(FStoreFileName);
                    DoLog("fresh TsgcHTTPServer_Users: GetUserCount = " +
                        oFresh.GetUserCount().ToString() + ", ValidateCredentials(\"" +
                        txtUser.Text + "\") = " +
                        JSONBool(oFresh.ValidateCredentials(txtUser.Text, txtPassword.Text)));
                }
                catch (Exception E)
                {
                    DoLog("fresh instance reload failed: " + E.Message);
                }
            }
            finally
            {
                oFresh.Dispose();
            }
        }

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

        private void ServeRequest(TsgcWSHTTPRequestInfo ARequestInfo,
            TsgcWSHTTPResponseInfo AResponseInfo)
        {
            // ... the tenant of this request was resolved by the server before any
            // ... user code ran, and is valid for the whole handler
            string vTenant = FServer.Tenant;
            string vDoc = RoutePath(ARequestInfo.Document, vTenant);

            DoLog(ARequestInfo.Command + " " + ARequestInfo.Document + "  tenant=\"" + vTenant +
                "\" (" + GetTenantModeName() + ")");

            if (vDoc == "/" || string.Equals(vDoc, "/index.html", StringComparison.OrdinalIgnoreCase))
            {
                AResponseInfo.ResponseNo = 200;
                AResponseInfo.ContentType = "text/html";
                AResponseInfo.CharSet = "utf-8";
                AResponseInfo.ContentText =
                    "<html><head><title>sgcWebSockets REST Server</title></head>" +
                    "<body><h1>sgcWebSockets REST Server demo</h1><ul>" +
                    "<li>GET /api/info</li><li>GET /api/tenant</li><li>GET /api/users</li>" +
                    "<li>GET or POST /api/users/add?user=&amp;password=&amp;roles=</li>" +
                    "<li>GET /api/users/enable?user=&amp;enabled=0</li>" +
                    "<li>GET or POST /api/login?user=&amp;password=</li>" +
                    "<li>GET /api/store/save</li><li>GET /api/store/load</li>" +
                    "<li>GET /api/store/reload</li>" +
                    "<li>GET /api/config?cors=1&amp;metrics=1&amp;health=1&amp;tenant=header</li>" +
                    "<li>GET /metrics</li><li>GET /health</li></ul>" +
                    "<h2>OpenAPI</h2><p>Served by a TsgcWSAPIServer_OpenAPI attached to this " +
                    "same server.</p><ul>" +
                    "<li><a href=\"" + CS_DEMO_OPENAPI_BASEPATH + "/docs\">" +
                    CS_DEMO_OPENAPI_BASEPATH + "/docs</a> (Swagger UI)</li>" +
                    "<li><a href=\"" + CS_DEMO_OPENAPI_BASEPATH + "/openapi.json\">" +
                    CS_DEMO_OPENAPI_BASEPATH + "/openapi.json</a> (the spec)</li>" +
                    "<li><a href=\"" + CS_DEMO_OPENAPI_BASEPATH + "/status\">" +
                    CS_DEMO_OPENAPI_BASEPATH + "/status</a> (operation getStatus)</li>" +
                    "<li><a href=\"" + CS_DEMO_OPENAPI_BASEPATH + "/users/" + CS_DEMO_ADMIN_USER +
                    "\">" + CS_DEMO_OPENAPI_BASEPATH + "/users/&lt;username&gt;</a> " +
                    "(operation getUser)</li></ul>" +
                    "<p>Admin console: not available, TsgcHTMLAdminConsole is a sgcHTML " +
                    "component and is not part of the managed migration.</p>" +
                    "<p>Tenant of this request: <b>" + vTenant + "</b></p></body></html>";
                return;
            }

            if (string.Equals(vDoc, "/api/info", StringComparison.OrdinalIgnoreCase))
            {
                WriteJSON(AResponseInfo, 200, BuildInfoJSON());
                return;
            }

            if (string.Equals(vDoc, "/api/tenant", StringComparison.OrdinalIgnoreCase))
            {
                WriteJSON(AResponseInfo, 200, "{\"tenant\":" + JSONString(vTenant) +
                    ",\"resolution\":" + JSONString(GetTenantModeName()) + ",\"host\":" +
                    JSONString(ARequestInfo.Host) + ",\"document\":" +
                    JSONString(ARequestInfo.Document) + ",\"headerName\":" +
                    JSONString(FTenancy.HeaderName) + ",\"headerValue\":" +
                    JSONString(GetHeaderValue(ARequestInfo, FTenancy.HeaderName)) + "}");
                return;
            }

            if (string.Equals(vDoc, "/api/users", StringComparison.OrdinalIgnoreCase))
            {
                WriteJSON(AResponseInfo, 200, BuildUsersJSON());
                return;
            }

            if (string.Equals(vDoc, "/api/users/add", StringComparison.OrdinalIgnoreCase))
            {
                string vUser = GetRequestParam(ARequestInfo, "user");
                string 
// ... trimmed
```
