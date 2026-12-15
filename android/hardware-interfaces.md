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

## Power

- `android.hardware.power.IPower` takes power hints from framework
  - `getSupportInfo` returns supported features
  - `setMode` enables/disables a mode
    - `LOW_POWER` is low-power to save battery
    - `SUSTAINED_PERFORMANCE` puts an perf upper bound
    - `FIXED_PERFORMANCE` puts both perf upper and lower bounds
    - `VR` is for vr
    - `LAUNCH` is for app launch
    - `EXPENSIVE_RENDERING` is for sf expensive effects
    - `INTERACTIVE` is tied to screen awake
    - `DEVICE_IDLE` is for when device is idle
    - `DISPLAY_INACTIVE` is for when all displays are off
    - `AUDIO_STREAMING_LOW_LATENCY` is for low-latency audio
    - `CAMERA_STREAMING_*` is for camera
    - `GAME` is for gaming
    - `GAME_LOADING` is for game loading
    - `DISPLAY_CHANGE` is for screen rotation, folding, etc.
    - `AUTOMOTIVE_PROJECTION` is for auto projection
  - `setBoost` boosts for a period of time
    - `INTERACTION` is for any user interaction
    - `DISPLAY_UPDATE_IMMINENT` is for when sf is about to send a frame after idling
    - `ML_ACC` is for ml acceleration
    - `AUDIO_LAUNCH` is for audio launch
    - `CAMERA_LAUNCH` is for camera launch
    - `CAMERA_SHOT` is for camera shot
  - `createHintSession` creates a ADPF session for a process
    - `updateTargetWorkDuration` specifies the target duration per cycle
    - `reportActualWorkDuration` reports the actual duration per cycle
    - the hal will tune perf such that actual meets target
  - `sendCompositionData` and `sendCompositionUpdate` are used by SF
    - it is simpler form of ADPF designed for SF
- potential low-level kernel mechanisms
  - `/sys/devices/system/cpu/cpufreq/*` for governor, min/max freq, etc.
  - `/sys/class/devfreq/*` for governor, min/max freq, etc.
  - `/sys/fs/cgroup/*/cpu.*` for uclamp, etc.
  - `/sys/fs/cgroup/*/cpuset.*` for affinity, etc.
  - `/sys/devices/virtual/workqueue/cpumask` for wq cpumask
  - `/sys/class/powercap` for intel PL1/PL2/PL4
  - icc bw vote
  - `/dev/cpu_dma_latency` for allowed cpu sleep states
  - `sched_setscheduler` and `sched_setattr` for ADPF session
  - `/proc/sys/vm/compact_memory` triggers compaction
