# HTTP Handlers

`HTTPHandler` is a function with interface `(nxt: HTTPFunc, ctx: HTTPContext) -> Future[HTTPContext | None]`

Handlers:
- headers
- status code
- events
- body
- routes 
- method (A.K.A. HTTP Verb)

## Headers

Module: `moona.http.response_headers`

- `header: (name: str, value: str) -> HTTPHandler`
- `content_type: (value: str) -> HTTPHandler`
- `content_type_application_json: HTTPHandler`
- `content_type_text_plain: HTTPHandler`

Module: `mona.http.request_headers`

- `has_header: (name: str) -> HTTPHandler`
- `has_header: (name: str, value: str) -> HTTPHandler`

> TODO `has_header: (predicate) -> HTTPHandler`

## Status codes

Module: `moona.http.response_status`

- `status: (code: int) -> HTTPHandler`
- `ok: HTTPHandler`
- `created: HTTPHandler`
- `accepted: HTTPHandler`
- `no_content: HTTPHandler`
- `bad_request: HTTPHandler`
- `unauthorized: HTTPHandler`
- `forbidden: HTTPHandler`
- `not_found: HTTPHandler`
- `method_not_allowed: HTTPHandler`
- `not_acceptable: HTTPHandler`
- `conflict: HTTPHandler`
- `gone: HTTPHandler`
- `unsupported_media_type: HTTPHandler`
- `unprocessable_entity: HTTPHandler`
- `precondition_required: HTTPHandler`
- `too_many_requests: HTTPHandler`
- `internal_error: HTTPHandler`
- `not_implemented: HTTPHandler`
- `bad_gateway: HTTPHandler`
- `service_unavailable: HTTPHandler`
- `gateway_timeout: HTTPHandler`
- `invalid_http_version: HTTPHandler`

## Body

Module: `moona.http.response_body`

- `set_raw: (data: bytes) -> HTTPHandler`
- `set_text: (data: str) -> HTTPHandler`
- `set_json: (data: BaseModel) -> HTTPHandler`
- `raw: (data: bytes) -> HTTPHandler` set_raw >> send_start >> send_body
- `text: (data: str) -> HTTPHandler` set_text >> send_start >> send_body
- `json: (data: BaseModel) -> HTTPHandler` set_json >> send_start >> send_body

Module: `moona.http.request_body`

- `bind_raw: (func: (bytes) -> HTTPHandler) -> HTTPHandler`
- `bind_text: (func: (str) -> HTTPHandler) -> HTTPHandler`
- `bind_int: (func: (int) -> HTTPHandler) -> HTTPHandler`
- `bind_dict: (func: (dict) -> HTTPHandler) -> HTTPhandler`
- `bind_dataclass: (func: (object) -> HTTPHandler) -> HTTPHandler` **???**
- `bind_model: (func: (BaseModel) -> HTTPHandler) -> HTTPHandler`

> TODO `bind_float: (func: (int) -> HTTPHandler) -> HTTPHandler`
> TODO `bind_guid: (func: (guid) -> HTTPhandler) -> HTTPHandler`

## Routes

Module: `moona.http.request_route`

- `route: (str) -> HTTPHandler`
- `route_ci: (str) -> HTTPHandler`
- `subroute: (str) -> HTTPHandler`
- `subroute_ci: (str) -> HTTPHandler`

> TODO `route_param: (str, (...) -> HTTPHandler) -> HTTPHandler`
> TODO `route_regex: (str) -> HTTPHandler`

## Methods

Module: `moona.http.request_methods`

- `method: (str) -> HTTPHandler`
- `GET: HTTPHandler`
- `POST: HTTPHandler`
- `PUT: HTTPHandler`
- `PATCH: HTTPHandler`
- `DELETE: HTTPHandler`
- `HEAD: HTTPHandler`
- `OPTIONS: HTTPHandler`
- `TRACE: HTTPHandler`
- `CONNECT: HTTPHandler`

## Events

- `receive: HTTPHandler`
- `start: HTTPHandler`
- `respond: HTTPHandler`

---

# HTTP Funcs

`HTTPFunc` is function that has the following interface: `HTTPContext -> Future[HTTPContext | None]` or `HTTPContext -> HTTPContext | None`.

- `set_closed: (bool) -> HTTPFunc`
- `set_started: (bool) -> HTTPFunc`
- `set_received: (bool) -> HTTPFunc`
- `set_response_header: (name: str, value: str) -> HTTPFunc`
- `set_response_status: (code: int) -> HTTPFunc`
- `set_response_body: (data: bytes) -> HTTPFunc`

# Getter Funcs

- `get_request_method`
- `get_request_path`
- `get_request_query_string`
- `get_request_headers`
- `get_request_body`
- `get_scope_type`
- `get_asgi_version`
- `get_asgi_spec_version`
- `get_http_version`
- `get_scheme`
- `get_client`
- `get_server`
- `get_response_body`
- `get_response_headers`
- `get_response_status`
- `get_received`
- `get_started`
- `get_closed`