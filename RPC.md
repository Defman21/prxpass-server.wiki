```coffeescript
class message
  sender string = "client" | "server"
  version int = 1
  rpc $rpc
    method string
    args []string

$rpc
namespace net
  [server]
  register(id string) -> net/notify(id)

  [server]
  notify(message string)

$rpc
namespace tcp
  [client]
  request(request HTTPRequest) -> tcp/response

  [server]
  response(response HTTPResponse)
```