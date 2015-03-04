First of all you need to download the package into your own environment.

```
composer require tcsehv/jwt-api-client
```

The next step is to add the ServiceProvider to the providers array in your app/config/app.php. In this case, the name of the service provider is a little bit different than other providers. This provider also acts as a connector.

```
<?php
'Tcsehv\JwtApiClient\Connectors\LaravelConnector',
?>
```

Afterwards, you need to publish the configuration file. When you've published it, you're able to edit the configuration to our own situation. By default, the configuration file is empty, so be sure you provide the correct data.

The authentication section is the most important section. In this part, you have to specify what type of authentication you want to use. If you want to start using basic authentication, an username and password are required. The other one is the token type. In this case, you need to provide an JWT token.

[Click here](https://github.com/TheConceptStore/jwt-api-client/wiki/Configuration-file-explained) for more information about the configuration file.

```
php artisan config:publish tcsehv/jwt-api-client
```

Finally you need to create an instance of the API client using the following code. This part is responsible to setup your client using the provided data from the configuration file.

```
<?php
$apiClient = App::make('apiClient')
?>
```