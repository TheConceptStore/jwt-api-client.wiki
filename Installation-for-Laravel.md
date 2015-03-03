First of all you need to download the package into your own environment.

```
composer require tcsehv/jwt-api-client
```

The next step is to add  the ServiceProvider to the providers array in your app/config/app.php. In this case, the name of the service provider is a little bit different than other providers. This provider is also action as a connector.

```
<?php
'Tcsehv\JwtApiClient\Connectors\LaravelConnector',
?>
```

Afterwards you need to publish the configuration file. When you've published it, you're able to edit the configuration to our own situation.

```
php artisan config:publish tcsehv/jwt-api-client
```

Finally you need to create an instance of the API client using the following code. This part is responsible to setup your client using the provided data from the configuration file.

```
<?php
$apiClient = App::make('apiClient')
?>
```