If you want to configure the game like **Game Mode**, production factors or speed levels, you can go ahead and use the existing Jinja2 template with the corresponding variables to do this. Here is a little documentation about them.

There are defaults sets in this file by the template. In order to change any value, simply edit the variable in the ansible inventory file and deploy the configuration

| Variable          |      Description                                         | Possible Values | Default Value  |
|-------------------|:--------------------------------------------------------:|----------------:|---------------:|
| booking_allowed | allow to pre-register to a new starting round | 0 or 1 | 0 |
| map_default | Default map for the game. Enter the filename ofthe map in map folder | filename string |
| special_default | map with specialized ressources. Enter the filename ofthe map in map folder | filename string |
| register_map | map to show on register page. Enter the filename ofthe map in map folder | filename string |
| world_map| little map to be shown for user. Enter the filename ofthe map in map folder | filename string |
| session_default_time | Default session time for the Game for logout to happen (is later modified depending on Game Mode or Premium) | 3600 |