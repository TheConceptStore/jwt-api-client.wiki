Once you've created the client for building an API call, there are a few helpers to make it more easy to create a new call. Below you will find the functions, which are available in the client class.

Every function in the ApiClient-class can be chained to make it a lot more useful.

|  Name  | Description  | 
|---|---|---|
| authenticate(auth)  | Authenticate API user  |
| header(key, value) | Add extra header for the Guzzle-client  | 
| endpoint(value)  | Specify endpoint for the call, you want to make   | 
| option(value) | Provide option for the query-string |

In most cases, it is not needed to use authenticate() and header(), 'cause these functions are only useful for authenticating an user and set a header value, which contains the required token.

If you are finished specifying your call, it is time to execute. These functions can also be chained to functions from the list above, but can't chain functions from the following list.

| Name | Description |
|---|---|---|
| get() | Fire GET command to API |
| post() | Fire POST command to API |
| options() | Fire OPTIONS command to API |
| patch() | Fire PATCH command to API |
| put() | Fire PUT command to API |

Finally, you will find a dummy call using the ApiClient.

```
<?php
$apiClient->endpoint('endpoint')
    ->option('first_key', 'first_value')
    ->option('second_key', 'second_value')
    ->get();
?>
```
In the case above, a GET command was fired to the previous specified API. In every situation, the response is a JSON-string.