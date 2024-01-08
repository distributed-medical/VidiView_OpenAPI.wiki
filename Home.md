# API description

## General
The API is implemented as a RESTful service in such a way that an experienced developer can quickly understand, and access data and functionality served by the VidiView Server.
The API follows the Hypertext Application Language (HAL) draft in a pragmatic way and tries to serve the client with application state wherever possible. This makes it easier to implement clients and follow the provided links to access different functions.

## Communication protocol
All communication between a client and the VidiView Server must be using the https protocol to ensure data integrity and security. This protocol ensures that data is encrypted between a client and the VidiView Server.

## Service identification
The VidiView Server service will identify itself using a certificate that is regularly renewed. The certificate contains the DNS name of the host, and its issuer (VidiView License Authority) should be trusted by clients.

## API key
In order to access the VidiView API, you need an API key. The API key indicates to the server what kind of application is accessing the API and in some cases information on the specific client.
In order to get an API key, you need to enter into an agreement with Distributed Medical.
The received API key should be added as an individual Http header like this:

`[X-api-key: dqTuMkIUR0m9/2MCcCcgLlz9x4bSXlOfgw==]`

The API key header must be added to any call to the API, otherwise a 403 Forbidden error will be returned with specific error code 1820 (see more about errors later on).

The real API key is built using the following pseudo code:

    `Byte[] buffer = new byte[n];`
    `buffer[0-15] = app-id`
    `buffer[16] = device-id length`
    `buffer[17-33] = device-id (this example using 16 bytes of device-id length)`
    `buffer[34-41] = utc time`
    `buffer[42..] = hash value`

* App-id will be a byte array value (16 bytes) that is received by Distributed Medical. This value must only be used by the specific application.
* Device-id length indicates the length of the device-id. 
* Device-id is a byte array value that uniquely identifies the device. The value is selected by the application and should remain unchanged for the lifetime of the application installation. This could be a GUID, or preferably a hardware-related token.
* UTC time is the number of seconds elapsed since 1970-01-01 in network byte order (big endian).
* Hash value is a SHA-256 hash value of the header data, concatenated with a secret key (also provided by Distributed Medical). 

The following code shows the values of a valid generated API-key:

    `[TestMethod]
        public void Create_Header_Api_Doc_Example()
        {
            // These values are presented in an example in the API documentation

            // App-id and secret key assigned by Distributed Medical.
            // Byte sequence for Guid {2b2a2928-2d2c-2f2e-3031-323334353637}
            var appId = new byte[] { 40, 41, 42, 43, 44, 45, 46, 47, 48, 49, 50, 51, 52, 53, 54, 55 }; 
            var secretKey = new byte[] { 100, 0, 200, 0, 100, 0, 200, 0, 100, 0, 200, 0, 100, 0, 200, 0 };

            // Hardware derived token 
            var deviceId = new byte[] { 20, 21, 22, 23, 24, 23, 22, 21, 20, 21, 22, 23, 24, 23, 22, 21 };
            var deviceIdLen = (byte)deviceId.Length;

            // 2022-12-05 13:37:54 +01:00 expressed
            // in seconds since 1970.
            var secondsSince1970 = 1670243874; // new DateTimeOffset(2022, 12, 05, 13, 37, 54,
                                               // TimeSpan.FromHours(1)).ToUnixTimeSeconds();

            var apiKey = new ApiKeyHeader(new Guid(appId), deviceId, secondsSince1970, secretKey);

            // API-key in human readable hex code
            var hexString = "28292a2b2c2d2e2f3031323334353637" // App-id
                          + "10" // Device-id length
                          + "14151617181716151415161718171615" // Device-id
                          + "00000000638de622" // Time since 1970
                          + "ed606a02baeb3a61720d19fcee0d0a7a4bd9b218752c4cbc5544f673d0edfb77"; // Hash

            // And the real header is Base64 encoded
            Assert.AreEqual("KCkqKywtLi8wMTIzNDU2NxAUFRYXGBcWFRQVFhcYFxYVAAAAA" +
                            "GON5iLtYGoCuus6YXINGfzuDQp6S9myGHUsTLxVRPZz0O37dw==", apiKey.Value);
}`

## Starting point
To start using the VidiView Service API, just point the VidiView API browser to the server’s address and append /vidiview/api/. For example:

https://demo0.vidiview.com/vidiview/api/

This is the starting point for the API and from there you can explore the API. You may also use a regular browser, but then you need to supply api key and authentication headers manually. 

To use the Chrome browser, we recommend the following extensions to improve the experience.
* **JSON Formatter.** This to format the returned JSON data in a more readable form
* **ModHeader.** This extension lets you specify the request headers manually.
* **ARC (Advanced REST client)**. This tool can be used to execute other methods than GET.
Tip! You may use the Chrome browser in addition to the API Browser, easily copying generated api key and authentication headers from the API Browser to the Chrome browser.

## Handling service response on initial call to the service
The user will enter a host name to be called. This should be treated as a URI in the following manner:
* If no scheme is specified, default must be https
* If no port is specified, default must be 443
* If no path is specified, default must be /vidiview/api/
From this, we can deduct that the user may enter a very specific address including a specific scheme, port and path. 

The response should be treated in the following manner:
* 200 OK: Expect the response to be a service response. If not parsable as expected Json response, display error message to user.
* 30x Redirected: If the Location header contains an idp= query parameter, expect this redirect to indicate an external IdP to be used for authentication before calling the API. See paragraph 7.7 below.
* 400 Bad request: Display error message to user
* 404 Not found:
    * If the path part isn’t /vidiview/api/, retry using the default path.
    * Display error message to user.
* 503 Service unavailable: 
    * If the path part isn’t /vidiview/api/, retry using the default path.
    * The VidiView Service is probably not available due to maintenance. 
        * Try to get additional maintenance information. 
        * Display error message to user.

# Follow the links

## General
Any REST/HAL service should provide the client with usable links to functions inside the API. It is important that the client follows these links, as opposed to hardcoding any URLs in the client. This ensures future compatibility with the service where resource’s URLs might change. Any such change would break a client that doesn’t look at the provided links.

## Links object
Any object returned to the user might contain a links object. This object exposes links that are relevant for the object’s current state.
If no relevant links exists for the current object, the links object will not be included in the returned data.
The links object name will always be _links (with a leading underscore).
The links object will contain a number of relations to other resources, applicable for the object in question.

Example:

    "_links": {
    "self": {
    "href": "https://dev0.vidiview.com/vidiview/api/studies/6b36007416c5425f877d03949165137e/images/490d6e3aca844099adf7bdb1ef304108/"
    },
    "thumbnail": {
    "href": "https://dev0.vidiview.com/vidiview/api/media/6b36007416c5425f877d03949165137e/thumbnail/490d6e3aca844099adf7bdb1ef304108.jpg{?                
    maxWidth,maxHeight}",
    "templated": "true",
    "type": "image/jpeg"
    },
    "enclosure": {
    "href": "https://dev0.vidiview.com/vidiview/api/media/6b36007416c5425f877d03949165137e/image/490d6e3aca844099adf7bdb1ef304108.mp4",
    "type": "video/mp4"
    }
    }

Each link consists of at least a relation name and a resource location. The relation name (Rel) is the name that the service has defined for a specific resource. This is the name that the client should be looking for in order to find the correct resource location.
By convention, the Rel name is a property name in the links object, and the value is a resource location object including at least the resource URI in its href property.

## Resource location
The href property is always an absolute URI (including scheme and authority) to where the client will find the resource. Normally, the authority (host name part) will be the same as the client has specified in the request, but in the future the service may return a reference to a different server that will service the request.

## Templated URIs
Sometimes the URI is templated (including additional parameters). In such a case, a property name templated will have its value set to true. It is expected of the client to replace the template variables with actual data. For detailed information on templated URIs, see RFC 6570 ( https://tools.ietf.org/html/rfc6570).

Normally, a template parameter found in the URI path is required, whereas parameters found in the query part are optional and will have a default value assigned to them if not supplied. 
**Note!** It is of utmost importance that any parameter that the client doesn’t know of, is removed from the URI before calling it. This will allow for future API expansions with new parameters, without breaking existing applications.

Example:

    "thumbnail": {
    "href": 
    "https://dev0.vidiview.com/vidiview/api/media/6b36007416c5425f877d03949165137e/thumbnail/490d6e3aca844099adf7bdb1ef304108.jpg{? 
    maxWidth,maxHeight}",
    "templated": "true",
    "type": "image/jpeg"
    }

## Type
For streaming media, the resource MIME-type is indicated with the link.

## Title
An optional title might be included in a title for improved readability.

## Http verb
Any http resource identified by a link, will be called with a specific http verb. The most common verb will be GET, but PUT, POST, DELETE etc. is also used. To know which verb to choose, this documentation should be consulted for each relation.


