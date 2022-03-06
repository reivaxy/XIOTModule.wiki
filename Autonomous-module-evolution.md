The first versions for the XIOTModule were only intended to be used in conjunction with a Iotinator master module. On first power up, they would connect to this master module using a factory default SSID exposed for 30 seconds by the master, then switch to the master-configured SSID.

This evolution intends to allow modules to work independently. The independent mode will be the factory default for all new modules, and can be then switched from an html config page.
Here is the workflow:
1. at first power up, a new module will expose the factory default SSID, on which it will expose its configuration page.user will connect to the factory default SSID, open the configuration page on which they will be able to:
