Screen settings are managed through the `xrandr` command line utililty. 

## Viewing current settings
1. Make sure you're logged in as the player user: `whoami` (should return player). If you're logged in as the cinemataztic user run `sudo su player` to switch to the player user.
2. Set the display variable: `export DISPLAY=:0`
3. Check the current settings: `xrandr`. The active mode is marked by an * in the resulting table.

## Changing display settings
1. Make sure you're logged in as the player user: `whoami` (should return player). If you're logged in as the cinemataztic user run `sudo su player` to switch to the player user.
2. Get the available modes as described in [previous section](#viewing-current-settings). 
3. Set the display variable: `export DISPLAY=:0` (if not already done in step 2).
4. Set to the mode you wish to use (e.g. 1920x1080 at 60Hz): `xrandr -s 1920x1080 -r 60`