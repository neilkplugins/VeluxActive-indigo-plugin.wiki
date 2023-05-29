# Plugin Configuration

The plugin configuration is relatively simple, just requiring your VELUX ACTIVE credentials. If successful you should then be able to add devices.  Please make sure you have this working in the App before you attempt plugin configuration

# Device Creation

The API does not report device or room naming, so unfortunately you will need to identify your blind/window/shutter manually from the list of addresses in the pull down. The plugin should support multiple homes if you have them linked to your account but this is untested.

VELUX ACTIVE Blinds appear as dimmer device, "on" is open (100% of the light) and "off" is closed with 0%.

# Plugin Menu Items

None of these should be required in normal usage, as authentication and token refresh is managed by the plugin.

## Write Config Information to the Event Log

This simply dumps the authentication information into the event log, that may be useful for debugging

## Re-authenticate with VELUX ACTIVE 

This does as it suggests, it will force a login to the Velux servers (editing the plugin configuration also does this)

## Re-fresh token manually (without re-authenticating)
You can do this if the token has expired because the server was not running for a period of time (this is normally done automatically)
