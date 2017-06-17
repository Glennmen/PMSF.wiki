# Config
Edit the config file so that the map will be loaded correctly.
## Map Settings
### Center coords
Edit these to your maps center coördinates.
```php
$startingLat = 41.771822;
$startingLng = -87.8549371;
```
### Anti scrape protection
With this settings you can choose the max area a user can get data from, this is a simple check that can prevent scrappers from getting your entire db or causing a huge server load.
Set to 0 to disable.
Set to 1 or higher (integer), setting it to 1 will let the user get data from an area of max ~110km<sup>2</sup>
```php
$maxLatLng = 1;
```
### Map title and language
```php
$title = "PMSF Glennmen";
$locale = "en";
```
### Google maps key
Add your Google maps api key here.
```php
$gmapsKey = "";
```
### Default map settings
With these settings you can choose what the default values will be when a user loads your map for the first time.
* Pokemon
Enable/disable if pokemon should get loaded on first visit.
Add pokemon to the default frontend filter list.
```php
$showPokemon = 'true';
$hidePokemon = '[10, 13, 16, 19, 21, 29, 32, 41, 46, 48, 50, 52, 56, 74, 77, 96, 111, 133,
                161, 163, 167, 177, 183, 191, 194, 168]'; 
```
* Gyms
Enable/disable if gyms should get loaded on first visit.
Enable/disable if gym sidebar should be used when gyms are enabled.
```php
$showGyms = 'false';
$gymSidebar = 'true';
```
* Pokestops
Enable/disable if pokestops should get loaded on first visit.
Show all or only lured pokestops if pokestops are enabled. **Leave 0 if you are using Monocle.** 
```php
$showPokestops = 'false';
$showLured = 0;
```
* Ranges
Enable/disable if ranges should get loaded on first visit.
```php
$showRanges = 'false';
```
## Data managment
This setting is not being used for now, IMO database purging should be done by the scanner and not the webserver.
## Database config
**IMPORTANT** Choose if you are using a Monocle or RocketMap database.
* Monocle
```php
$map = "monocle"; 
```
* RocketMap
```php
$map = "rm"; 
```
### Database connection settings
```php
$db = new Medoo([// required
    'database_type' => 'mysql',                                   // mysql/mariadb/pgsql/sybase/oracle/mssql/sqlite
    'database_name' => 'Monocle',
    'server' => '127.0.0.1',
    'username' => 'database_user',
    'password' => 'database_password',
    'charset' => 'utf8',

    // [optional]
    //'port' => 5432,
]);
```