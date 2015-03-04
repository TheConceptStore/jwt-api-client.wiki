This page will give you a coverage about the different paramters, which are named in the configuration file. 

First of all, there is some functionality to sent emails, when there was a problem using the client.

| Parameter  | Description  |
|---|---|---|---|---|
| mailFrom  | The client will send an email, when an error occurred.   |
|  mailTo | This email address receives the sent mail  |

There is also a section to configure your API.

| Parameter  | Description  |
|---|---|---|---|---|
|url|The URL, where your API is reachable|
|name|The name of the API, required for the required header (ex. application/vnd.&lt;name&gt;.&lt;version&gt;+json)|
|version|The current version of the API, you want to use|

Finally, you will find an authentication section in the configuration file.

| Parameter | Description |
|---|---|
|default|This parameters specified the type, you want to use to setup the connection|

In the types list, there were two different types specified: basic and token. In this case, the login procedure needs an username and password. Using these two parameters, there will be generated an token. 

It is also possible to provide a custom token. This token is an [JWT-token](http://jwt.io/)


