The first versions of the XIOTModule were only intended to be used in conjunction with a Iotinator master module.

On first power up, they would connect to this master module using a factory default SSID exposed for 30 seconds by the master, then switch to the master-configured SSID.

This evolution intends to allow modules to work independently. The independent mode will be the factory default for all new modules, and can be then switched from an html config page.

Here is the workflow:
1. at first power up, a new module will expose the factory default SSID (with default factory PWD), on which it will expose its configuration page.

1. user will connect to the factory default SSID, open the configuration page on which they will be able to:
> * switch the autonomous flag if the module should not be autonomous
> * replace the factory default SSID and PWD with custom ones so that only authorized people can connect to autonomous module. For non autonomous module, user can change the SSID and PWD to match the one exposed by Iotinator master module.
> * For autonomous modules user will setup the home SSID/PWD to connect to in order to fetch current date/time from an NTP server.

3. At next power ups or resets:
> * non autonomous module will connect to Iotinator SSID (either configured at previous step, or fetched from Iotinator master using factory default SSID)
> * autonomous module will expose an AP using the SSID and PWD configured at previous step, and connect to home SSID configured at previous step.

Both will keep exposing their configuration page.
