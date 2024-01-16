# DRPC Code Design

## JSON-RPC Request object

### Required fields
jsonrpc: `'2.0'`
valid: Exact match

method: `string`
valid: Cannot be rpc-internal method ('rpc.<method>')

### Optional fields
params: `string[] | { [key: string]: string}`

id: `string | number | null`
valid: Number must be positive integer >= 1, assumed to be notification if not present

## JSON-RPC Response object

### Required fields
jsonrpc: `'2.0'`
valid: Exact match

result: `any`
valid: Cannot exist if error

error: `Error`
valid: Cannot exist if result

id: `string | number | null`
valid: Must match id in request object, null if error detecting id in request object, null if invalid JSON batch call

## JSON-RPC Error object

### Required fields
code: `number`
valid: Must be an integer

message: `string`

### Optional fields
data: `primitive | structured`

## DIDComm RPC Request object

### Required fields
@type: `'https://didcomm.org/drpc/1.0/request'`
valid: Exact match

@id: `string`
valid: As defined in RFC 0005 DIDComm

request: `Request | Request[]`
valid: As defined in JSON-RPC Request object 

## DIDComm RPC Response object

### Required fields
@type: `'https://didcomm.org/drpc/1.0/response'`
valid: Exact match

@id: `string`
valid: As defined in RFC 0005 DIDComm

response: `Response | Response[]`
valid: As defined in JSON-RPC Response object, omit if request object batch contains all notifications

~thred: `string`,
valid: As defined in RFC 0005 DIDComm

## JSON-RPC Error Codes
Code              | Message           | Meaning
--                | --                | --
-32700            | Parse error       | Invalid JSON was received by the server. An error occurred on the server while parsing the JSON text.
-32600            | Invalid Request   | The JSON sent is not a valid Request object.
-32601            | Method not found  |	The method does not exist / is not available.
-32602            | Invalid params    |	Invalid method parameter(s).
-32603            | Internal error    |	Internal JSON-RPC error.
-32000 to -32099  | Server error      |	Reserved for implementation-defined server-errors.