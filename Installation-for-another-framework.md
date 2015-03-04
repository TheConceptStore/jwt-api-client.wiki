If you are using another Framework such as Zend, than you have to setup the configuration by yourself. This file must match the following boilerplate.

```
<?php
$config = [
    'mailFrom' => '',
    'mailTo' => [],

    'configuration' => [
        'url' => '',
        'name' => '',
        'version' => ''
    ],
    
    'authentication' => [
        'default' => '',

        'types' => [
            'basic' => [
                'username' => '',
                'password' => '',
            ],
            'token' => [
                'key' => '',
            ]
        ]
    ]
];
?>
```

When you've created the boilerplate and saved it into a file, it is time to setup a new connector. The constructor of this connector accepts an array (see above) or a string. This string contains an absolute location to a file, which contains the previous configuration.

[Click here](https://github.com/TheConceptStore/jwt-api-client/wiki/Configuration-file-explained) for more information about the configuration file.

An example:

```
<?
$connector = new \Tcsehv\JwtApiClient\Connectors\ApiConnector($config);
?>
```

Sometimes, it is necessary to create your own client. Therefore, you can build a new class using the following structure.

```
<?php
use Tcsehv\JwtApiClient\Resources\Client\ClientInterface;
use Tcsehv\JwtApiClient\Resources\ApiClient;

class DummyClient extends ClientInterface {
    
    public function __construct(ApiClient $apiClient) {
    
    }
}
?>
```

Every time, a new client class was created, an instance of ApiClient is required. This instance is required to communicate with the API, which was specified in your configuration file.