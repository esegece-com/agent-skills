# TsgcHTTPGateway

unit: sgcHTTP_Gateway
Edition: Enterprise

Add `sgcHTTP_Gateway` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

FastCGI and SCGI gateway for the sgcWebSockets HTTP servers. It forwards selected requests to FastCGI backends (PHP-FPM, php-cgi) and SCGI backends (Python applications) over TCP, so no Apache or nginx is needed in front of them.

**TsgcHTTPGateway** is a non-visual component, found on the **SGC HTTP** palette page next to TsgcHTTPServer. It lets an sgcWebSockets HTTP server forward requests to applications that speak the **FastCGI** or the **SCGI** protocol, the same job done by Apache mod_proxy_fcgi and mod_proxy_scgi or by the nginx fastcgi_pass and scgi_pass directives. The server keeps the client connection, the TLS layer, HTTP/1.1 and HTTP/2, authentication and every other feature, and the gateway only translates the request into a CGI environment, sends it to the backend and copies the backend answer into the HTTP response.

It works with TsgcWebSocketHTTPServer and TsgcHTTPServer. The component is not linked to a server by a property: you call its **Process** method from the OnCommandGet and OnCommandOther events of the server, and the method decides whether the request belongs to one of the configured backends.

### When to use it

- To serve PHP pages or a PHP application (WordPress, Laravel, Symfony...) from a Delphi server, through PHP-FPM or `php-cgi -b`.
- To publish a Python application served by an SCGI or FastCGI server (for example flup) next to your own endpoints, on the same port and with the same certificate.
- To replace an Apache or nginx front end that was only there to talk FastCGI or SCGI to a backend.

The units are `sgcHTTP_Gateway` (the component), `sgcHTTP_Gateway_Classes`, `sgcHTTP_Gateway_FastCGI` and `sgcHTTP_Gateway_SCGI`.

### Quick Start: PHP

Start the PHP FastCGI backend. On Windows run `php-cgi.exe -b 127.0.0.1:9000`. On Linux PHP-FPM listens on a TCP address, for example `listen = 127.0.0.1:9000`, or on a Unix-domain socket, for example `listen = /run/php/php8.3-fpm.sock`. For a socket use the URL `fcgi://unix:/run/php/php8.3-fpm.sock`, which sets the UnixSocket property of the handler. Then add a handler for the `.php` files and set the folder where the scripts live, as the PHP backend sees it.

```pascal
oGateway := TsgcHTTPGateway.Create(nil);
oHandler := oGateway.Handlers.Add('*.php', 'fcgi://127.0.0.1:9000');
oHandler.DocumentRoot := 'C:\www';
oHandler.DirectoryIndex := 'index.php';

oServer := TsgcWebSocketHTTPServer.Create(nil);
oServer.Port := 8080;
oServer.OnCommandGet := OnCommandGetEvent;
oServer.OnCommandOther := OnCommandOtherEvent;
oServer.Active := True;

procedure TForm1.OnCommandGetEvent(AContext: TIdContext;
  ARequestInfo: TIdHTTPRequestInfo; AResponseInfo: TIdHTTPResponseInfo);
begin
  if oGateway.Process(AContext, ARequestInfo, AResponseInfo) then
    exit;
  // ... requests not handled by the gateway
end;

procedure TForm1.OnCommandOtherEvent(AContext: TIdContext;
  ARequestInfo: TIdHTTPRequestInfo; AResponseInfo: TIdHTTPResponseInfo);
begin
  if oGateway.Process(AContext, ARequestInfo, AResponseInfo) then
    exit;
end;
```

A request for `/index.php` is sent to the backend with `SCRIPT_FILENAME=C:/www/index.php`. Requests for other files (images, CSS, JavaScript) do not match the handler, so Process returns False and your code answers them.

**Important:** do not set the DocumentRoot of the server to the folder of the PHP scripts. The server answers files found in its own DocumentRoot before OnCommandGet is called, so it would send the source code of the scripts to the client instead of running them. Keep the static files in a different folder, or serve the static files (images, CSS, JavaScript) from OnCommandGet when Process returns False, reading them from the handler DocumentRoot and never sending the scripts themselves. The demo `Demos\Delphi\HTTP\08.FastCGI_Gateway` does this.

A request for a folder, such as `/` or `/blog/`, does not match `*.php` by itself. Set the DirectoryIndex property of the handler, as in the example above, and `/blog/` is sent to the backend as `/blog/index.php`, while REQUEST_URI stays `/blog/`. When DocumentRoot is a folder of this machine, a request for `/blog` without the trailing slash is answered with a 301 redirect to `/blog/`.

Pretty URLs, such as `/blog/hello-world/`, do not map to a file and are usually routed by a front controller script. Set the FallbackResource property of the handler to the URL path of that script and the requests that do not map to a file or folder of DocumentRoot are sent to it, with REQUEST_URI unchanged. For WordPress installed in `x:\wwwroot\wordpress`, use the handler `*.php`, DocumentRoot `x:\wwwroot`, DirectoryIndex `index.php` and FallbackResource `/wordpress/index.php`.

### Quick Start: Python SCGI application

Run the Python application with an SCGI server listening on a TCP port, for example a WSGI application served by flup: `WSGIServer(app, bindAddress=('127.0.0.1', 4000)).run()` with `from flup.server.scgi import WSGIServer`. Then mount it under a path of the server.

```pascal
oGateway.Handlers.Add('/app/', 'scgi://127.0.0.1:4000');
```

A request for `/app/users/1` is sent with `SCRIPT_NAME=/app` and `PATH_INFO=/users/1`, which is what a WSGI application expects when it is mounted under `/app`. The OnCommandGet and OnCommandOther code is the same as in the PHP example.

**Process**

**Process** returns `True` when a handler matched the request and the response was filled, also when the response is an error produced by the gateway (403, 502, 503 or 504) or the 301 redirect of a folder requested without the trailing slash. It returns `False` when no handler matched, and then the response is untouched. Pass the `AContext` of the event whenever you have it: the overload without `AContext` takes SERVER_PORT from the Host header and cannot detect TLS, so HTTPS is never sent to the backend.

The call blocks the request thread until the backend has answered or a timeout has expired.

### Handler matching

The handlers are checked in collection order and the first enabled handler whose **Path** matches the request document wins. The pattern also decides how the path is split into SCRIPT_NAME and PATH_INFO.

| Pattern | Matches | Example request | SCRIPT_NAME | PATH_INFO |
| --- | --- | --- | --- | --- |
| `*.php` | Any path with a segment that ends with the extension, case-insensitive. | `/index.php/a/b` | `/index.php` | `/a/b` |
| `/app/` | Paths that start with the prefix. A pattern ending with `/` is a prefix. | `/app/users/1` | `/app` | `/users/1` |
| `/` | Every request. | `/users/1` | (empty) | `/users/1` |
| `/status` | Any other value matches the exact path, or the path followed by `/`. | `/status/db` | `/status` | `/db` |

Prefix and exact patterns are compared case-sensitively. An empty Path never matches, and a handler with Enabled set to False is skipped.

### CGI environment

For every request the gateway builds the variables below, in this order, following RFC 3875 and the variables PHP and WSGI expect. Then it adds the variables of the handler **Environment** property, which replace generated variables with the same name, and finally it calls OnBeforeRequest, where the list can still be changed.

| Variable | Value |
| --- | --- |
| `GATEWAY_INTERFACE` | Always `CGI/1.1`. |
| `SERVER_SOFTWARE` | Value of the ServerSoftware property, `sgcWebSockets` by default. |
| `SERVER_NAME` | Host name of the Host header, without the port. When the request has no Host header, the local IP address of the connection. |
| `SERVER_ADDR` | Local IP address of the connection. Sent only when the connection exposes it. |
| `SERVER_PORT` | Local port of the connection. When it is not available, the port of the Host header, or `443` for TLS connections and `80` otherwise. |
| `SERVER_PROTOCOL` | HTTP version of the request, `HTTP/1.1` when it is unknown. |
| `REQUEST_METHOD` | Method of the request: GET, POST, PUT, DELETE... |
| `REQUEST_URI` | Request target exactly as received, path and query string. |
| `QUERY_STRING` | Part of the request target after `?`, not decoded. Always sent, empty when there is no query string. |
| `SCRIPT_NAME` | Part of the path that matched the handler, see Handler matching. For a path ending with `/` served through DirectoryIndex, the path followed by the index file name. |
| `PATH_INFO` | Rest of the path after SCRIPT_NAME. Sent only when it is not empty. |
| `DOCUMENT_ROOT` | Handler DocumentRoot without the trailing separator, with `/` as separator also on Windows: `C:\www` is sent as `C:/www`. Sent only when DocumentRoot is set. |
| `SCRIPT_FILENAME` | DocumentRoot followed by SCRIPT_NAME, with `/` as separator, for example `C:/www/index.php`. This is what Apache sends on Windows, and PHP applications such as WordPress compare it with their own paths written with `/`. Sent only when DocumentRoot is set. |
| `PATH_TRANSLATED` | DocumentRoot followed by PATH_INFO, with `/` as separator. Sent only when DocumentRoot is set and PATH_INFO is not empty. |
| `CONTENT_TYPE` | Content-Type of the request body. Sent only for requests with a body. |
| `CONTENT_LENGTH` | Size in bytes of the request body. Sent only for requests with a body. |
| `REMOTE_ADDR` | IP address of the client. |
| `REMOTE_PORT` | Port of the client. Sent only when the connection exposes it. |
| `HTTPS` | `on`. Sent only for TLS connections. |
| `REQUEST_SCHEME` | `https` for TLS connections, `http` otherwise. |
| `REDIRECT_STATUS` | Always `200`. php-cgi refuses to run a script without it when cgi.force_redirect is enabled. |
| `HTTP_*` | One variable per request header: the name in upper case with `-` replaced by `_`, so `X-Forwarded-For` becomes `HTTP_X_FORWARDED_FOR`. Repeated headers are joined with `,`, and Cookie headers with `;`. Content-Type and Content-Length are not repeated here because they have their own variables. |

### Response

- A `Status` header of the backend (for example `Status: 404 Not Found`) sets the status code and the reason phrase. A status line such as `HTTP/1.1 200 OK`, sent by some SCGI backends, is accepted too.
- Without a Status header the response is `302` when the backend sends a `Location` header, and `200` otherwise.
- The other headers are copied to the response. Repeated headers are kept, so several `Set-Cookie` headers reach the client. Connection, Keep-Alive, Transfer-Encoding and Content-Length are not copied, because the server sets them.
- The body is read completely into memory before the response is sent to the client. There is no streaming, so long running streaming responses from a backend, such as server-sent events, are not supported.

### Error responses

When the gateway itself cannot complete the request, it fills the response with a short HTML page and the status code below, and then fires OnError. Errors returned by the application, for example a PHP page that answers 500, are normal responses and are copied to the client unchanged.

| Status | Cause |
| --- | --- |
| `403 Forbidden` | The request path contains a `..` segment or a null character. The backend is not contacted. |
| `502 Bad Gateway` | The backend is unreachable or refused the connection, closed the connection before the response was complete, or sent an invalid response. Exceptions raised in OnBeforeRequest are answered with 502 too. |
| `503 Service Unavailable` | The FastCGI backend answered that it is overloaded. |
| `504 Gateway Timeout` | The connection was not established within ConnectTimeout, or the backend did not send data within ReadTimeout. |

### Security

- A `Proxy` request header is never sent as `HTTP_PROXY`, which protects the backend against the httpoxy vulnerability.
- Request headers whose name contains characters other than letters, digits and `-` are ignored. A header such as `X_Forwarded_For` cannot spoof the variable built from `X-Forwarded-For`.
- Paths with `..` segments are answered with 403, so SCRIPT_FILENAME is always inside DocumentRoot. The file system is never checked for these paths, neither for DirectoryIndex nor for the folder redirect.
- `REDIRECT_STATUS=200` is sent so php-cgi can keep cgi.force_redirect enabled.
- Only bind the backends to a local or private address (for example 127.0.0.1). FastCGI and SCGI have no authentication, and anyone who can reach the backend port can run its scripts.

### Protocols

- **FastCGI:** the gateway uses the Responder role, one request per connection at a time (no multiplexing). KeepAlive is False by default, so every request uses a new connection. When KeepAlive is enabled it sends FCGI_KEEP_CONN and keeps the idle connections in a pool, up to MaxIdleConnections per handler. Enable it only for backends that handle several connections at the same time, such as PHP-FPM with a process pool or a threaded Python FastCGI server. A single `php-cgi.exe -b` process on Windows serves one connection at a time, so leave KeepAlive False for it. Output the backend writes to stderr (for example PHP errors and warnings) is reported in OnStdErr.
- **SCGI:** one connection per request, closed when the response has been read.

### Limitations

It does not start CGI or FastCGI processes itself, the backend must be already running. FastCGI multiplexing and the Authorizer and Filter roles are not supported.

### Demo

Find a full example in the folder **Demos\Delphi\HTTP\08.FastCGI_Gateway**.

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `Handlers: TsgcHTTPGatewayHandlers` | [TsgcHTTPGatewayHandlers](../types/TsgcHTTPGatewayHandlers.md) | `__property TsgcHTTPGatewayHandlers * Handlers;` | Collection of handlers. Each handler maps a path pattern to a FastCGI or SCGI backend. |
| `ServerSoftware: string` | `string` | `__property UnicodeString ServerSoftware;` | Value sent to the backends in the SERVER_SOFTWARE variable. |
| `Version: String (read-only)` | `String` | `__property UnicodeString Version /* read-only */;` | Read-only string exposing the sgcWebSockets library version. |

## Events

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `OnBeforeRequest: TsgcHTTPGatewayBeforeRequestEvent` | [TsgcHTTPGatewayBeforeRequestEvent](../types/TsgcHTTPGatewayBeforeRequestEvent.md) | `__property TsgcHTTPGatewayBeforeRequestEvent OnBeforeRequest;` | Fires before a request is sent to the backend, so the CGI environment can be changed for that request. |
| `OnError: TsgcHTTPGatewayErrorEvent` | [TsgcHTTPGatewayErrorEvent](../types/TsgcHTTPGatewayErrorEvent.md) | `__property TsgcHTTPGatewayErrorEvent OnError;` | Fires when the gateway answers a request with an error of its own: 403, 502, 503 or 504. |
| `OnStdErr: TsgcHTTPGatewayStdErrEvent` | [TsgcHTTPGatewayStdErrEvent](../types/TsgcHTTPGatewayStdErrEvent.md) | `__property TsgcHTTPGatewayStdErrEvent OnStdErr;` | Fires when a FastCGI backend writes to its error stream, for example PHP errors and warnings. |

## Methods

Delphi

```pascal
function Process(ARequestInfo: TIdHTTPRequestInfo; AResponseInfo: TIdHTTPResponseInfo): Boolean;
function Process(AContext: TIdContext; ARequestInfo: TIdHTTPRequestInfo; AResponseInfo: TIdHTTPResponseInfo): Boolean;
```

C++Builder

```cpp
bool __fastcall Process(TIdHTTPRequestInfo * ARequestInfo, TIdHTTPResponseInfo * AResponseInfo);
bool __fastcall Process(TIdContext * AContext, TIdHTTPRequestInfo * ARequestInfo, TIdHTTPResponseInfo * AResponseInfo);
```

| Methods | Description |
| --- | --- |
| `Process` | Forwards an HTTP request to the backend of the first matching handler and fills the response. Returns False when no handler matches. |

## Method details

### Process

Forwards an HTTP request to the backend of the first matching handler and fills the response. Returns False when no handler matches.

```pascal
function Process(ARequestInfo: TIdHTTPRequestInfo; AResponseInfo: TIdHTTPResponseInfo): Boolean;
function Process(AContext: TIdContext; ARequestInfo: TIdHTTPRequestInfo; AResponseInfo: TIdHTTPResponseInfo): Boolean;
```

```cpp
bool __fastcall Process(TIdHTTPRequestInfo * ARequestInfo, TIdHTTPResponseInfo * AResponseInfo);
bool __fastcall Process(TIdContext * AContext, TIdHTTPRequestInfo * ARequestInfo, TIdHTTPResponseInfo * AResponseInfo);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `AContext` | `TIdContext` | Context of the connection, as received in OnCommandGet or OnCommandOther. Used to read the local and remote addresses and ports and to detect TLS. |
| `ARequestInfo` | `TIdHTTPRequestInfo` | Request received by the server. |
| `AResponseInfo` | `TIdHTTPResponseInfo` | Response filled with the answer of the backend, or with an error page. |

**Returns:** `True` when a handler matched the request and the response was filled, also for error responses (403, 502, 503, 504) and for the 301 redirect of a folder requested without the trailing slash (see DirectoryIndex). Also `True` when the request is sent to a FallbackResource. `False` when no handler matched (`Boolean`).

**Remarks**

This is the recommended overload. SERVER_ADDR, SERVER_PORT, REMOTE_PORT, HTTPS and REQUEST_SCHEME are taken from the connection. When the connection does not expose its binding, SERVER_ADDR and REMOTE_PORT are not sent and SERVER_PORT is taken from the Host header.

Use it only when the connection context is not available. Without the context, SERVER_PORT is the port of the Host header, or 80 when the Host header has no port, SERVER_ADDR and REMOTE_PORT are not sent, and TLS is not detected, so `HTTPS` is never sent and REQUEST_SCHEME is always `http`.

Call Process at the beginning of OnCommandGet and OnCommandOther of TsgcWebSocketHTTPServer or TsgcHTTPServer, for HTTP/1.1 and HTTP/2 requests. The method performs these steps:

1. Finds the first enabled handler whose Path matches `ARequestInfo.Document`. For a path ending with `/`, the DirectoryIndex of each handler is tried before its own Path. If there is none, the fallback step below applies. When the fallback does not apply either, it returns `False` without touching the response.
2. Answers `403 Forbidden` when the path contains a `..` segment or a null character, without contacting the backend.
3. Answers a `301` redirect to the path followed by `/` when the request is for a folder of DocumentRoot without the trailing slash and DirectoryIndex finds an index file in it, without contacting the backend.
4. Sends the request to a FallbackResource when DocumentRoot is a folder of this machine and the path is not an existing file or folder. This applies when no handler matched, using the first handler whose FallbackResource covers the path, and when the matching handler has no script for the path. The request is sent with SCRIPT_NAME set to FallbackResource, without PATH_INFO, and with the original REQUEST_URI and QUERY_STRING. The index, direct matches and the folder redirect always take priority.
5. Builds the CGI environment, applies the Environment of the handler and fires OnBeforeRequest.
6. Sends the environment and the request body to the backend and reads the whole response into memory.
7. Copies the status, the headers and the body to `AResponseInfo`.

Process does not raise exceptions for backend failures: they are converted into `502`, `503` or `504` responses and reported in OnError. The call blocks the request thread until the backend has answered or a timeout has expired, and it can be called from many request threads at the same time.

**Example**

```pascal
procedure TForm1.OnCommandGetEvent(AContext: TIdContext;
  ARequestInfo: TIdHTTPRequestInfo; AResponseInfo: TIdHTTPResponseInfo);
begin
  if oGateway.Process(AContext, ARequestInfo, AResponseInfo) then
    exit;
  // ... requests not handled by the gateway
end;
```

```cpp
void __fastcall TForm1::OnCommandGetEvent(TIdContext *AContext,
  TIdHTTPRequestInfo *ARequestInfo, TIdHTTPResponseInfo *AResponseInfo)
{
  if (oGateway->Process(AContext, ARequestInfo, AResponseInfo))
    return;
  // ... requests not handled by the gateway
}
```

```pascal
if oGateway.Process(ARequestInfo, AResponseInfo) then
  exit;
```

