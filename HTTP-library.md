CCTweaks ships with several extensions to the default [HTTP API](http://www.computercraft.info/wiki/HTTP_(API)).

### Requests

#### `http.fetch(url:string, data:string|nil, headers:table|nil, verb:string|nil):boolean,string|nil`
`http.fetch` is pretty much identical to [`http.request`](http://www.computercraft.info/wiki/Http.request) with two differences:

 - You can pass a 4th argument to `http.fetch` to specify the HTTP verb which should be used. Valid values are "GET", "POST", "HEAD", "OPTIONS", "PUT", "DELETE" and "TRACE". If you want to use another verb you can use `X-HTTP-Method-Override` in the header.
 - An invalid URL will return `false` with the error message rather than queuing a `http_failure` event.

```lua
assert(http.request("https://example.com", "some=data", nil, "PUT"))
```

### Responses

#### Response is included in `http_failure` event.
The 3rd argument of the `http_failure` event is the response.

```lua
while true do
  local event, url, b, c = os.pullEvent()
  if event == "http_success" and url == targetUrl then 
    return true, b -- Handle is 2nd argument in http_success
  elseif event == "http_failure" and url == targetUrl then
    return false, c -- Handle is 3rd argument in http_failure
  end
end
```

#### `getResponseHeaders():table`
Return a hashmap of all headers to a list of values set.

```lua
local table = http.get("http://github.com").getResponseHeaders()
--[[
{
  ["Content-length"] = { [0] = "0" },
  ["Connection"] = { [0] = "close" },
  ["Location"] = { [0] = "https://github.com/" },
}
]]
```