# TsgcHTTPGateway - Example

Extracted from `FHTTPGateway.pas` in the **20.HTTP_Protocol/18.FastCGI_SCGI_Gateway** demo: the interface `uses` clause, the `TsgcHTTPGateway` instance declarations and the routines that use them.

API reference: [TsgcHTTPGateway](../reference/api/TsgcHTTPGateway.md)
Source demo: `20.HTTP_Protocol/18.FastCGI_SCGI_Gateway` (file `FHTTPGateway.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Classes, Graphics, Controls, Forms,
  Dialogs, StdCtrls, ExtCtrls, SyncObjs,
  // indy
{$IFDEF SGC_INDY}sgcIdContext{$ELSE}IdContext{$ENDIF},
{$IFDEF SGC_INDY}sgcIdCustomHTTPServer{$ELSE}IdCustomHTTPServer{$ENDIF},
  // sgc
  sgcBase_Classes, sgcSocket_Classes, sgcTCP_Classes, sgcWebSocket_Types,
  sgcWebSocket_Classes, sgcWebSocket_Server, sgcWebSocket, sgcHTTP_Gateway,
  sgcHTTP_Gateway_Classes;

    gateway: TsgcHTTPGateway;

procedure TFRMHTTPGateway.DoLoadHandlers;
var
  i, j: Integer;
  vLine, vPath, vURL, vIndex, vIndexHTML: string;
  oHandler: TsgcHTTPGatewayHandler;
begin
  gateway.Handlers.Clear;
  FHandlersHTML := '';
  // ... extensions never served as static files: php plus the extension of
  // every *.ext handler, so the source of a script is never sent
  FScriptExtensions := ';.php;';
  for i := 0 to memoHandlers.Lines.Count - 1 do
  begin
    vLine := Trim(memoHandlers.Lines[i]);
    if (vLine = '') or (vLine[1] = '#') then
      Continue;
    j := Pos('=', vLine);
    if j < 2 then
    begin
      DoLog('#invalid handler line, use path=url: ' + vLine);
      Continue;
    end;
    vPath := Trim(Copy(vLine, 1, j - 1));
    vURL := Trim(Copy(vLine, j + 1, Length(vLine)));
    Try
      oHandler := gateway.Handlers.Add(vPath, vURL);
      oHandler.DocumentRoot := FDocumentRoot;
      // ... the index file and the fallback script only apply to the FastCGI
      // handlers, the SCGI app answers the paths that end with a slash itself
      vIndex := '';
      vIndexHTML := '';
      if oHandler.Protocol = gwpFastCGI then
      begin
        oHandler.DirectoryIndex := FDirectoryIndex;
        if FDirectoryIndex <> '' then
        begin
          vIndex := ' (DirectoryIndex ' + FDirectoryIndex + ')';
          vIndexHTML := ', DirectoryIndex <code>' + HTMLEncode(FDirectoryIndex)
            + '</code>';
        end;
        // ... the requests that do not map to an existing file or folder
        // run this script, for the pretty URLs of WordPress, Laravel...
        oHandler.FallbackResource := FFallbackResource;
        if FFallbackResource <> '' then
        begin
          vIndex := vIndex + ' (FallbackResource ' + FFallbackResource + ')';
          vIndexHTML := vIndexHTML + ', FallbackResource <code>' +
            HTMLEncode(FFallbackResource) + '</code>';
        end;
      end;
      if Copy(oHandler.Path, 1, 2) = '*.' then
        FScriptExtensions := FScriptExtensions +
          LowerCase(Copy(oHandler.Path, 2, Length(oHandler.Path))) + ';';
      DoLog('#handler ' + oHandler.Path + ' => ' + oHandler.URL + vIndex);
      FHandlersHTML := FHandlersHTML + '<li><code>' + HTMLEncode(oHandler.Path)
        + '</code> &rarr; <code>' + HTMLEncode(oHandler.URL) + '</code>' +
        vIndexHTML + '</li>';
    Except
      On E: Exception do
        DoLog('#invalid handler "' + vLine + '": ' + E.Message);
    End;
  end;
  if FHandlersHTML = '' then
    FHandlersHTML := '<li>No handlers configured.</li>';
end;

procedure TFRMHTTPGateway.DoProcessRequest(AContext: TIdContext;
  ARequestInfo: TIdHTTPRequestInfo; AResponseInfo: TIdHTTPResponseInfo);
var
  vLocation: string;
begin
  // ... the gateway answers the request when a handler matches the path
  if gateway.Process(AContext, ARequestInfo, AResponseInfo) then
  begin
    // ... redirects, for example /dir to /dir/ when DirectoryIndex is set
    vLocation := '';
    if (AResponseInfo.ResponseNo >= 300) and (AResponseInfo.ResponseNo < 400)
      and (AResponseInfo.Location <> '') then
      vLocation := ' -> ' + AResponseInfo.Location;
    DoLog('< ' + IntToStr(AResponseInfo.ResponseNo) + ' ' + ARequestInfo.Command
      + ' ' + ARequestInfo.URI + vLocation);
    exit;
  end;

  // ... no handler matches, serve the file of the DocumentRoot if it exists
  // (css, js, images...)
  if DoServeStaticFile(ARequestInfo, AResponseInfo) then
  begin
    DoLog('< 200 ' + ARequestInfo.Command + ' ' + ARequestInfo.URI +
      ' (static)');
    exit;
  end;

  // ... answer a page that explains the demo, with status 404 for any path
  // other than the root
  DoHelpPage(ARequestInfo, AResponseInfo);
  if ARequestInfo.Document = '/' then
    DoLog('#no handler for ' + ARequestInfo.Command + ' ' + ARequestInfo.URI)
  else
  begin
    AResponseInfo.ResponseNo := 404;
    DoLog('< 404 ' + ARequestInfo.Command + ' ' + ARequestInfo.URI);
  end;
end;

procedure TFRMHTTPGateway.gatewayBeforeRequest(Sender: TObject;
  Handler: TsgcHTTPGatewayHandler; ARequestInfo: TIdHTTPRequestInfo;
  const Environment: TStrings);
var
  vScript: string;
begin
  vScript := Environment.Values['SCRIPT_FILENAME'];
  if vScript <> '' then
    vScript := ' (' + vScript + ')';
  DoLog('> ' + ARequestInfo.Command + ' ' + ARequestInfo.URI + ' => ' +
    Handler.URL + vScript);
end;

procedure TFRMHTTPGateway.gatewayStdErr(Sender: TObject;
  Handler: TsgcHTTPGatewayHandler; const Text: string);
begin
  DoLog('[stderr] ' + Handler.URL + ': ' + Trim(Text));
end;

procedure TFRMHTTPGateway.gatewayError(Sender: TObject;
  Handler: TsgcHTTPGatewayHandler; ARequestInfo: TIdHTTPRequestInfo;
  StatusCode: Integer; const Error: string);
var
  vURL: string;
begin
  vURL := '';
  if Assigned(Handler) then
    vURL := ' ' + Handler.URL;
  DoLog('[error] ' + IntToStr(StatusCode) + vURL + ': ' + Error);
end;

```

