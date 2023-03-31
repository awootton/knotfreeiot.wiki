## Device commands
Here is a description of the base commands provided by the mqtt5nano library. Version v0.5.2

Note that the 'unlock' icon, 🔓, means that the command does not require encryption. (That lock is open even if it doesn't look like it.)

```help``` returns this list from your device which might be different depending on the version. Applications (eg thermometer, scroller, etc) will have additional commands. It is easy to add your own commands (see this wiki). 

The commands are available in a Serial Monitor/Terminal (which never requires encryption), on the local wifi network by HTTP, by HTTP at knotfree.net, and also via MQTT5. The HTTP versions of the commands work in any browser but the encrypted commands are impossible to type by hand. In the browser a '/' is used between the words in a command instead of a space.

Here is an example of a 'device' that takes commands over the web. [http://get-unix-time.knotfree.net/help](http://get-unix-time.knotfree.net/get/short/name) Note that it's commands are different since it's not from mqtt5nano.(it's in Go and not C++)

### [favicon.ico] shortest png in the world🔓

The web browsers of the world constantly ask for this. It returns a PNG file of a green square. This is the only command that doesn't return text output.

### [freemem] count of free memory
This command returns the free memory available on the device. A typical value for an ESP8266 is 25296

### [get WiFi] WiFi name
This will return the name of your wifi, if set by ```set wifi```. Aka SSID.

### [get admin hint] admin key start.🔓

### [get c] temperature in °C 🔓


### [get f] temperature in °F 🔓

### [get humidity] humidity in % 🔓

### [get local peers] list http servers on local net.

### [get long name] long name is unique over the world.🔓

### [get pass] WiFi password

### [get pubk] device public key.🔓

### [get short name] name on local net.🔓

### [get time] seconds since 1970🔓

### [get token] returns 'claims' from token.

### [get wifi list] list of local wifi nets

### [help] lists all commands.🔓

### [served] count of requests served since reboot.

### [set admin password] the passphrase for admin access.

### [set device password] the passphrase for this device.

### [set long name] +1 set long name is unique over the world

### [set pass] +1 set WiFi pass

### [set short name] +1 the '.local.' name.

### [set time] adjust the clock as necessary. Not safe.

### [set token] +1 set access token

### [set wifi] +1 set WiFi name

### [settings erase] +1 erase all the settings with code KILLMENOW

### [status] mqtt status

### [status] WiFi status

### [uptime] time since last reboot.

### [version] mqtt5nano version
Returns the version of mqtt5nano on the device. eg ```v0.5.0 mqtt5nano```
