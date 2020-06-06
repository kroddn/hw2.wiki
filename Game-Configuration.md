If you want to configure the game like **Game Mode**, production factors or speed levels, you can go ahead and use the existing Jinja2 template with the corresponding variables to do this. Here is a little documentation about them.

There are defaults sets in this file by the template. In order to change any value, simply edit the variable in the ansible inventory file and deploy the configuration

| Variable          | Description                                         | Possible Values | Default Value  |
|:-------------------|:--------------------------------------------------------|:----------------|:---------------|
| booking_allowed | allow to pre-register to a new starting round | 0 or 1 | 0 |
| map_default | Default map for the game. Enter the filename ofthe map in map folder | filename string | map_shinta_europa_400x400.png |
| special_default | map with specialized ressources. Enter the filename ofthe map in map folder | filename string | special_shinta_europa_400x400.png |
| register_map | map to show on register page. Enter the filename ofthe map in map folder | filename string | registermap_shinta_europa_400x400.jpg |
| world_map| little map to be shown for user. Enter the filename ofthe map in map folder | filename string | clanmap_shinta_europa_400x400 |
| session_default_time | Default session time for the Game for logout to happen (is later modified depending on Game Mode or Premium) | 3600 |
| mode_apocalypse | Enable game mode Apocalypse | 0 or 1 | 0 |
| mode_speed | Enable game speed mode to | 0 or 1 | 0 |
| mode_hispeed | Enable game HI-speed mode to | 0 or 1 | 0 |
| hw2dev | Enable Development mode ot show more outputs | 0 or 1 | Empty |
| test_mode | Enable test mode to have more debug output | 0 or 1 | 0 |
| no_security | Disable Security Features like Login Captcha | 0 or 1 | 1 |
| sms_service | Disables/Enalbes SMS Support | 0 or 1 | 0 |
| sms_premium_keyword | Keyword used for SMS sending for recipient | string | HOLY WARS |
| premium_test_duration | How long is the test duration for Premium | integer | 7 |
| max_inactivity | Max inactivity before locking account. Enter Math calc here or simply seconds | String | 21*24*3600 |
| noob_time | Noob Time where attacks can not be done. Enter Math calc here or simply seconds | string | 7 * 24 * 60 * 60 |
| tick| Defines the general TickRate in seconds | integer | 600 |
| click_bonuspoints| Defines how much bonuspoints a player receives after click_bonuspoints_time passed | integer | 1 |
| click_bonuspoints_time| Defines after how much time player receives bonuspoints | integer | 3600 |


