# Indigo Daikin Wifi Controller Plugin

## Plugin Configuration

![Indigo Plugin Configuration Dialogue](https://user-images.githubusercontent.com/12731595/120513702-704c7f80-c3c4-11eb-921b-928fb73d93b1.png)

The plugin configuration is extremely simple, options include

**Enable debugging**  - Enable debugging mode, when required will increase logging information to assist in identifying issues

**Polling Frequency**  - The frequency that the plugin will poll the wifi controller to update status, control and consumption data

**Request Timeout** - The timeout period for making API requests to the wifi controller

Once the plugin is configured, you can now go ahead and create a wifi controller device

# Device Creation 

![Device Creation dialogue](https://user-images.githubusercontent.com/12731595/120515037-cf5ec400-c3c5-11eb-8b9f-80ba9fb34f16.png)

The device only has two configuration options, the first is the IP address of the wifi controller.  This is validated and you will not be able to close the window unless a connection can be made to a controller at the address you enter.

The second option is to choose if your unit is configured for Celsius or Fahrenheit and must match the configuration of your AC unit.  It does not translate the values, it simply impacts the presentation of the temperature in the UI states, and the temperature range validation for set points.

# Device Details and Custom States

![Device Details](https://user-images.githubusercontent.com/12731595/120515894-b3a7ed80-c3c6-11eb-96f3-473f85c413af.png)

The Daikin Device does not maintain separate Setpoints for Cooling and Heating (as you change mode the setpoint remains the same) so the Cool and Heat setpoints in Indigo are synchronised.


