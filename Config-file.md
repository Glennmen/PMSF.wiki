## Contents
* [[Map Settings|Config-file#map-settings]]
* [[Frontend Settings|Config-file#frontend-settings]]
    * [[Marker Settings|Config-file#marker-settings]]
    * [[Location & Search Settings|Config-file#location--search-settings]]
    * [[Notification Settings|Config-file#notification-settings]]
    * [[Style Settings|Config-file#style-settings]]
* [[Data Managment|Config-file#data-managment]]
* [[Database Config|Config-file#database-config]]
## Map Settings
### Center Coords
Edit these to your maps center coördinates.
```php
$startingLat = 41.771822;
$startingLng = -87.8549371;
```
### Anti Scrape Protection
* With these settings you can choose the max area a user can get data from, this is a simple check that can prevent scrappers from getting your entire db or causing a huge server load.
Set to 0 to disable.
Set to 1 or higher (integer), setting it to 1 will let the user get data from an area of max ~110km<sup>2</sup>
```php
$maxLatLng = 1;
```
* Set the max zoom out level a user can zoom out on the map. 
Set to 0 to disable.
11 ~= 1 $maxLatLng, lower is the further you can zoom out.
```php
$maxZoomOut = 11;
```
### Map Title and Language
```php
$title = "PMSF Glennmen";
$locale = "en";
```
### Google Maps Key
Add your Google maps api key here.
```php
$gmapsKey = "";
```
### Google Analytics Tracking ID
Add your Google Analytics Tracking ID here, leave "" if you don't use Google Analytics.
```php
$gAnalyticsId = ""; 
```
### Piwik Analytics
Add your Piwik Analytics info here, leave "" if you don't use Piwik Analytics.
```php
$piwikUrl = "";
$piwikSiteId = "";
```
### PayPal
Add your PayPal donation url here, leave "" if you don't use PayPal donation.
```php
$paypalUrl = "";
```
### MOTD
Add a message of the day popup. $motdContent can contain html code.
```php
$motdTitle = "Message of the Day";
$motdContent = "This is an example MOTD<br>Do whatever you like with it.";
```
## Frontend Settings
### Marker Settings
With these settings you can choose what the default values will be when a user loads your map for the first time.
* Pokemon
    * Enable/disable if pokemon option should be visible on the frontend.
    * Enable/disable if pokemon should get loaded on first visit.
    * Enable/disable show level 30+ pokemon data.
```php
$noPokemon = false;
$enablePokemon = 'true';
$noHighLevelData = false;
````
* Pokemon Filter
    * Enable/disable if pokemon filter should be visible on the frontend.
    * Add pokemon to the default frontend filter list.
```php
$noHidePokemon = false;
$hidePokemon = '[10, 13, 16, 19, 21, 29, 32, 41, 46, 48, 50, 52, 56, 74, 77, 96, 111, 133,
                  161, 163, 167, 177, 183, 191, 194, 168]';  
```
* Gyms
    * Enable/disable if gym option should be visible on the frontend.
    * Enable/disable if gyms should get loaded on first visit.
    * Enable/disable if gym sidebar option should be visible on the frontend.
    * Enable/disable if gym sidebar should be used when gyms are enabled.
```php
$noGyms = false;
$enableGyms = 'false';
$noGymSidebar = false;
$gymSidebar = 'true';
```
* Raids
    * Enable/disable if raid option should be visible on the frontend.
    * Enable/disable if raid option should get loaded on first visit.
    * Enable/disable if only active raids should be shown on first visit.
    * Set minimum raid level.
    * Set maximum raid level.
```php
$noRaids = false;
$enableRaids = 'false';
$activeRaids = 'false';
$minRaidLevel = 1;
$maxRaidLevel = 5;
```
* Pokestops
    * Enable/disable if pokestop option should be visible on the frontend.
    * Enable/disable if pokestops should get loaded on first visit.
    * Show all or only lured pokestops if pokestops are enabled.
```php
$noPokestops = false;
$enablePokestops = 'false';
$enableLured = 1; 
```
* Scanned Locations
    * Enable/disable if scanned locations option should be visible on the frontend.
    * Enable/disable if scanned locations should get loaded on first visit.
```php
$noScannedLocations = false;
$enableScannedLocations = 'false'; 
```
* Spawn Points
    * Enable/disable if spawn points option should be visible on the frontend.
    * Enable/disable if spawn points should get loaded on first visit.
```php
$noSpawnPoints = false;
$enableSpawnPoints = 'false';
```
* Ranges
    * Enable/disable if ranges option should be visible on the frontend.
    * Enable/disable if ranges should get loaded on first visit.
```php
$noRanges = false;
$enableRanges = 'false';
```
### Location & Search Settings
* Search Location
    * Enable/disable if change location option should be visible on frontend.
```php
$noSearchLocation = false;
```
* Start Map at My Location
    * Enable/disable if start map at my location option should be visible on frontend.
    * Enable/disable start map at my location default setting.
```php
$noStartMe = false;
$enableStartMe = 'false';
```
* Start Map at Last Location
    * Enable/disable if start map at last location option should be visible on frontend.
    * Enable/disable start map at last location default setting.
```php
$noStartLast = false;
$enableStartLast = 'false';
```
* Follow Me
    * Enable/disable if follow me option should be visible on frontend.
    * Enable/disable follow me default setting.
```php
$noFollowMe = false;
$enableFollowMe = 'false';
```
* Spawn Area
    * Enable/disable if spawn area option should be visible on frontend.
    * Enable/disable spawn area default setting.
```php
$noSpawnArea = false;
$enableSpawnArea = 'false';
```
### Notification Settings
* Notify Pokemon
    * Enable/disable if notify pokemon option should be visible on frontend.
    * Default setting for notify pokemon. [] for empty.
```php
$noNotifyPokemon = false;
$notifyPokemon = '[201]';
```
* Notify Rarity
    * Enable/disable if notify rarity option should be visible on frontend.
    * Default setting for notify rarity. [] for empty. ["Common", "Uncommon", "Rare", "Very Rare", "Ultra Rare"]
```php
$noNotifyRarity = false;
$notifyRarity = '[]';
```
* Notify IV
    * Enable/disable if notify IV option should be visible on frontend.
    * Default setting for notify IV. '""' for empty.
```php
$noNotifyIv = false;
$notifyIv = '""';
```
* Notify Raid
    * Enable/disable if notify raid option should be visible on frontend.
    * Default setting for notify raid. 0 to disable.
```php
$noNotifyRaid = false;
$notifyRaid = 5;
```
* Notify Sound
    * Enable/disable if notify sound option should be visible on frontend.
    * Enable/disable notify sound default setting.
```php
$noNotifySound = false;
$notifySound = 'false';
```
* Notifiy Cries
    * Enable/disable if notify cries option should be visible on frontend.
    * Enable/disable notify cries default setting.
```php
$noCriesSound = false;
$criesSound = 'false';
```
### Style Settings
* Map Style
    * Enable/disable if map style option should be visible on frontend.
    * Default setting for map style. roadmap, satellite, hybrid, nolabels_style, dark_style, style_light2, style_pgo, dark_style_nl, style_pgo_day, style_pgo_night, style_pgo_dynamic
```php
$noMapStyle = false;
$mapStyle = 'style_pgo_dynamic';
```
* Icon Style
    * Enable/disable if icon style option should be visible on frontend.
    * Default setting for icon style. normal, monoclelow, monoclehq, shiny, shinyback
```php
$noIcons = false;
$icons = 'monoclehq'; 
```
* Icon Size
    * Enable/disable if icon size option should be visible on frontend.
    * Default setting for icon size. -8, 0, 10, 20
```php
$noIconSize = false;
$iconSize = 0;
```
* Gym Style
    * Enable/disable if gym style option should be visible on frontend.
    * Default setting for gym style. ingame, shield
```php
$noGymStyle = false;
$gymStyle = 'ingame'; 
```
* Location Marker Style
    * Enable/disable if location marker style option should be visible on frontend.
    * Default setting for location marker style. none, google, red, red_animated, blue, blue_animated, yellow, yellow_animated, pokesition, pokeball
```php
$noLocationStyle = false;
$locationStyle = 'none'; 
```
## Data Managment
This setting is not being used for now, IMO database purging should be done by the scanner and not the webserver.
## Database Config
**IMPORTANT** Choose if you are using a Monocle or RocketMap database.
* Monocle
```php
$map = "monocle"; 
```
* RocketMap
```php
$map = "rm"; 
```
### Database Connection Settings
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