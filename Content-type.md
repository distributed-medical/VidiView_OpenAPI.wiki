## Request content type
All requests to the API should indicate the type of content the request contains.
For the time being, all requests must use content type `application/json` alternatively `application/hal+json.`

In general, any request that is made using PUT or POST methods, should use the same object structure as received when making the corresponding GET requests.

## Accepted content type

## Response content type

## Encoding
By adding an Accept-Encoding: gzip header, any response will be compressed. Both gzip and deflate compression is supported.
