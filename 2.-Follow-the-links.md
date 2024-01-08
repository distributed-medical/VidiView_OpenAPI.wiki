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

