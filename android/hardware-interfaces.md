# Android Hardware Interfaces

## Thermal

- `android.hardware.thermal.IThermal` provides stats but no controls
  - thermal hal is autonomous
  - `getCoolingDevicesWithType` enumerates cooling devs
    - `type` is `FAN`, `BATTERY`, `CPU`, `GPU`, etc.
    - `name` is unique descriptive name
    - `value` is the throttle power state
      - 0 is unthrottled
    - `powerLimitMw` is the power budget
    - `powerMw` is the average power over `timeWindowMs` window
    - `timeWindowMs` is the window
  - `getTemperaturesWithType` enumerates thermal zones
    - `type` is `CPU`, `GPU`, `BATTERY`, `SKIN`, etc.
    - `name` is unique descriptive name
    - `value` is the temperature (unless virtual sensor)
    - `throttlingStatus` is `NONE`, `LIGHT`, `MODERATE`, to `SHUTDOWN`
  - `getTemperatureThresholdsWithType` enumerates thermal thresholds
    - `type` and `name` are the same as in `Temperature`
    - `hotThrottlingThresholds` is an array of temps indexed by `ThrottlingSeverity`
    - `coldThrottlingThresholds` is an array of temps indexed by `ThrottlingSeverity`
  - `registerThermalChangedCallbackWithType` registers a thermal cb
    - `notifyThrottling` notifies when a thermal zone throttles
  - `registerCoolingDeviceChangedCallbackWithType` registers a cooling cb
    - `notifyCoolingDeviceChanged` notifies when a cooling dev throttles
  - `forecastSkinTemperature`
- critital thermal throttling
  - these trigger without thermal hal
  - kernel can define trip points and cooling devs for thermal zones
  - ec does the same on itself
  - soc has a last line of defense against permanent damage
- thermal hal responsibilities
  - kernel cooling devs are the low-level controls
    - the hal typically uses only cpufreq and devfreq devs
      - fans are typically controlled by ec
    - once the policy determines the power state for a cooling dev, the hal
      writes to `/sys/class/thermal/cooling_deviceN/cur_state`
      - cpufreq translates the state to `FREQ_QOS_MAX`
      - devfreq translates the state to `DEV_PM_QOS_MAX_FREQUENCY`
      - power hal also uses qos so the two interact nicely
  - kernel thermal zones are raw inputs
    - they are used to build virtual sensors
  - virtual sensors define the policy
    - e.g., when skin sensor reaches degree X, update cooling dev to state Y
    - skin sensor can consist of one or more raw inputs
    - skin sensor can affect power states of one or more cooling devs
    - skin sensor defines how `ThrottlingSeverity` is mapped to power states
      of cooling devs
      - there are 7 severities: `NONE`, `LIGHT`, `MODERATE`, `SEVERE`,
        `CRITICAL`, `EMERGENCY`, `SHUTDOWN`
      - numbers of power states match numbers of cpufreq/devfreq freqs
      - the hal decides how the two are mapped
