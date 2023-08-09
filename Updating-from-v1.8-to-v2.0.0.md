Because V2.0.0 is a huge update, you must make changes to your existing configurations to ensure you transition smoothly between the two versions.

## Updating the Config
V1.8 has `Config version 1.4` and as of V2.0.0 you will use `Config version v1.5`.
V1.5 adds some new features to the config and changes some old features.


Cut & paste your existing config version to another location on your PC (e.g. your desktop).
Run the plugin so it creates the new config file (when starting V2.0.0 for the first time after having used an older version you will see a few error messages in the Log. Don't worry, we will fix these as well :) ).

Open your old config and the new one. compare the two and change the fields that stayed the same with the info from your old config. After that feel free to mess around with the new features. Your config is now up to date and working :)



## The DataBase
as of V2.0.0, we make use of a database to save all your game info. as well as cooldowns and grid locations.
this makes the plugin less heavy and more accurate (Cooldown will now remember the cooldown after a restart and not reset after a restart).
