**[ This page is work in progress ]**

This documentation refers to Manoc 3.
# Client notes

## Parameters

Many API methods take optional parameters. For GET requests, any parameters not specified as a segment in the path can be passed as an HTTP query string parameter:

$ curl -i "https://manoc.mydomain.com/api/v1/dhcp/leases?server=dhcp.mydomain.com"

For non GET requests, parameters not included in the URL should be encoded as JSON with a Content-Type of ‘application/json’.

## Client Errors

There are three possible types of client errors on API calls that receive request bodies:
- Sending invalid JSON will result in a 400 Bad Request response.
- Sending the wrong type of JSON values will result in a 400 Bad Request response.
- Sending invalid fields will result in a 422 Unprocessable Entity response.

# Server notes

All API controllers extend Manoc::Controller::APIv1