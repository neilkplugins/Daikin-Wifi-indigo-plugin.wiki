# Indigo Daikin Wifi Controller Plugin

## Plugin Configuration

![Indigo Plugin Configuration Dialogue](https://user-images.githubusercontent.com/12731595/120513702-704c7f80-c3c4-11eb-921b-928fb73d93b1.png)

The plugin configuration is extremely simple, options include

*  **Enable debugging**  - Enable debugging mode, when required will increase logging information to assist in identifying issues

*  **Polling Frequency**  - The frequency that the plugin will poll the wifi controller to update status, control and consumption data

*  **Request Timeout** - The timeout period for making API requests to the wifi controller

Once the plugin is configured, you can now go ahead and create a wifi controller device

# Device Creation 

![Device Creation dialogue](https://user-images.githubusercontent.com/12731595/120919075-a719e280-c6af-11eb-856e-57a49a26b9ea.png)

The device has three configuration options, the first is the IP address of the wifi controller.  This is validated and you will not be able to close the window unless a connection can be made to a controller at the address you enter.

The second option is to choose if your unit is configured for Celsius or Fahrenheit and must match the configuration of your AC unit.  It does not translate the values, it simply impacts the presentation of the temperature in the UI states, and the temperature range validation for set points.

The third option defines the behaviour of the native Indigo Cool and Heat Setpoints. If you select "Synchronise Indigo and Controller Set Points" then changes made to the set points via the Daikin App or the Remote will be synchronised and change the setpoint in the device instance of the plugin.  This is the most likely expected behaviour, but if you effectively want Indigo to maintain "standard" Setpoints as you change mode and ignore any manual changes then you can deselect this, or indeed have two device instances with the second being used to enforce scheduled mode changes to known values. The device state "setpoint_temp" will reflect the current actual setpoint if the control has been overridden.  If this doesn't make sense, just ignore it, you could do the same by using absolute setpoints in actions when you change mode.

# Device Details and Custom States

![Device Details](https://user-images.githubusercontent.com/12731595/120919132-f19b5f00-c6af-11eb-8fff-100b5fbad5ec.png)

The Daikin Device does not maintain separate Setpoints for Cooling and Heating (as you change mode the setpoint remains the same) so the Cool and Heat setpoints in Indigo are synchronised and not maintained independently, the exception being if you move from Dry or Fan only mode, then the last used Heat, Cool or Auto setpoint is restored.

The main device state shows the actual room temperature (as well as in the device details pane)

The Air Conditioning mode can be set from the menu pull down in the thermostat controls, and can switch between
* Off - the AC unit will be powered off
* Heat On - AC unit in heat mode
* Cool On - AC unit in cool mode
* Auto Heat/Cool Mode

The Program Heat, Program Cool and Program Auto modes are not supported, but when set via a device action Program Heat will actually select Heat mode, with the others following the same pattern

Total Usage shows the total cumulative energy consumption for the AC unit in kWh for up to a maximum of 2 years.  The reset is not implemented as this is synchronised to the device itself.

## Custom states

**auto_setpoint, last_cool_setpoint, last_heat_setpoint** are states that represent the last used setpoint for those functions when the device is in Dry or Fan Only Mode (the normal setpoint will show "--").

**fan_direction** shows the fan direction status, as either an alpha numeric or descriptive text as the Indigo UiValue
* Value 0 - No motion
* Value 1 - Vertical Motion
* Value 2 - Horizontal Motion
* Value 3 - Vertical and Horizontal Motion

**fan_rate** shows the fan speed as
* Value A - Automatic
* Value B - Silent
* Value 3 - Speed Level 1
* Value 4 - Speed Level 2
* Value 5 - Speed Level 3
* Value 6 - Speed Level 4
* Value 7 - Speed Level 5

**outside_temp** the temperature measured by the outside unit

**mode** shows the operating mode raw device state
* Value 2 - Dry/Dehumidify Mode
* Value 3 - Cool Mode
* Value 4 - Heat Mode
* Value 6 - Fan Only Mode
* Value 0/1/7 - Automatic Mode

**Operation Mode** maps to the Indigo operation modes
* Auto - for automatic mode
* De-Humidify - for De-Humidify/Dry mode
* Cooling - Cool Mode
* Heating - Heat Mode
* Fan - Fan Only Mode

**setpoint_humidity** shows the target humidity when in Dry mode

**setpoint_temp** is the main device setpoint, synchronised with the Indigo cool/heat setpoint

**today_cool_consump, today_heat_consump, week_cool_consump, week_heat_consump, year_cool_consump, year_heat_consump** 

all show the energy consumption in kWh for respective period.

**unit_power** shows the overall power state

# Device Custom Actions

![](https://user-images.githubusercontent.com/12731595/120919582-4213bc00-c6b2-11eb-838f-be0364b8a737.png)

These are largely self explanatory and allow you to set the device to modes not supportive by the native Indigo thermostat device.






