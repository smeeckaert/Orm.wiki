# ORM Wiki

## Installation

Clone the depot and add the Orm namespace in your autoloader.

Then put database informations in your application bootstrap.

```php
$dsn      = 'mysql:dbname=YOUR_DB;host=YOUR_HOST';
$user     = 'YOUR USER';
$password = 'YOUR_PASSWORD';
\Orm\DB::init($dsn, $user, $password);
```