# Mitsubishi CN105 ESPHome

This project is a firmware for ESP32 microcontrollers supporting UART communication via the CN105 Mitsubishi connector. Its purpose is to enable complete control of a compatible Mitsubishi heat pump through Home Assistant, a web interface, or any MQTT client.

It uses the ESPHome framework and is compatible with the Arduino framework and ESP-IDF.

This component version is an adaptation of [geoffdavis's esphome-mitsubishiheatpump](https://github.com/geoffdavis/esphome-mitsubishiheatpump). Its purpose is to integrate the Mitsubishi heat pump protocol (enabled by the [SwiCago library](https://github.com/SwiCago/HeatPump)) directly into the ESPHome component classes for a more seamless integration.

The intended use case is for owners of a Mitsubishi Electric heat pump or air conditioner that includes a CN105 communication port to directly control their air handler or indoor unit using local communication through a web browser, or most commonly, the [HomeAssistant](https://www.home-assistant.io/) home automation platform. Installation requires the use of a WiFi capable ESP32 or ESP8266 device, modified to include a 5 pin plug to connect to the heat pump indoor unit. ESPHome is used to load the custom firmware onto the device, and the web browser or HomeAssistant software is used to send temperature setpoints, external temperature references, and settings to the heat pump. Installation requires basic soldering skills, and basic skills in flashing a firmware to a microcontroller (though ESPHome makes this as painless as possible).

The benefits include fully local control over your heat pump system, without reliance on a vendor network. Additional visibility, finer control, and even improved energy efficiency and comfort are possible when utilizing the remote temperature features.

> [!CAUTION]
> Use at your own risk.
> This is an unofficial implementation of the reverse-engineered Mitsubishi protocol based on the Swicago library. The authors and contributors have extensively tested this firmware across several similar implementations and forks. However, it's important to note that not all units support every feature. While free to use, it is at your own risk. If you are seeking an officially supported method to remotely control your Mitsubishi device via WiFi, a commercial solution is available [here](https://www.mitsubishi-electric.co.nz/wifi/).

### New Features

- Support Fahrenheit users better by mapping unit conversions to Mitsubishi's "creative" math, ensuring that HomeAssistant and external thermostats stay in sync. Thanks [@ams2990](https://github.com/ams2990) and [@dsstewa](https://github.com/dsstewa)!
- Additional components for supported units: vane orientation (fully supporting the Swicago map), compressor frequency for energy monitoring, and i-see sensor.
- Additional diagnostic sensors for understanding the behavior of the indoor units while in AUTO mode.
- Additional sensors for power usage and outdoor temperature (not supported by all units).
- Code is divided into distinct concerns for better readability.
- Extensive logging for easier troubleshooting and development.
- Ongoing refactoring to further improve the code quality.
- Enhanced UART communication with the Heatpump to eliminate delays in the ESPHome loop(), which was a limitation of the original [SwiCago library](https://github.com/SwiCago/HeatPump).
- Byte-by-byte reading within the loop() function ensures no data loss or lag, as the component continuously reads without blocking ESPHome.
- UART writes are followed by non-blocking reads. The responses are accumulated byte-by-byte in the loop() method and processed when complete, allowing command stacking without delays for a more responsive UI.

### Retained Features

This project maintains all functionalities of the original [geoffdavis](https://github.com/geoffdavis/esphome-mitsubishiheatpump) project, including:

- Wireless Mitsubishi Comfort HVAC equipment control via ESP8266 or ESP32, using the [ESPHome](https://esphome.io) framework.
- Instant feedback of command changes via RF Remote to HomeAssistant or MQTT.
- Direct control independent of the remote.
- A slightly modified version of the [SwiCago/HeatPump](https://github.com/SwiCago/HeatPump) Arduino library for direct communication via the internal `CN105` connector.
- Full mode and vane orientation support (added as an extra component within the Core Climate Component).
- Thermostat in HomeAssistant with compressor frequency monitoring (an extra component within the Core Climate Component).

## Requirements

- [ESPHome](https://esphome.io/) - Minimum version 1.18.0, installed independently or as an add-on in HomeAssistant

## Supported Microcontrollers

> [!IMPORTANT]
> ESP8266 boards such as the WeMos D1 Mini clones (LOLIN in particular) tend to be unreliable in this application, and may require an external voltage regulator to work. While some users have successfully used ESP8266 based devices, if you are purchasing new hardware for use with this project, it is recommended to focus on the more modern and powerful ESP32-S3 based devices.

- Generic ESP32 Dev Kit (ESP32): tested
- M5Stack ATOM Lite : tested
- M5Stack ATOM S3 Lite: tested w/ [modifications](https://github.com/echavet/MitsubishiCN105ESPHome/discussions/83)
- M5Stack NanoC6: [tested over both wifi and thread](https://github.com/echavet/MitsubishiCN105ESPHome/discussions/340)
- M5Stack StampS3
- Seeed Studios Xiao ESP32S3: tested
- WeMos D1 Mini Pro (ESP8266): tested (but not currently recommended, see above)

## Supported Mitsubishi Climate Units

Generally, indoor units with a `CN105` header are compatible. Refer to the [HeatPump wiki](https://github.com/SwiCago/HeatPump/wiki/Supported-models) for a comprehensive list. Additionally, Mitsubishi units listed as compatible with the [Mitsubishi PAC-USWHS002-WF-2 Kumo Cloud interface](https://mylinkdrive.com/USA/Controls/kumo_cloud/kumo_cloud_Devices/PAC_USWHS002_WF_2?product) will _likely_ be compatible with this project, as they use the same CN105 connector and serial protocol.

Units tested by project contributors include:

- `MFZ-KA09NA`
- `MLZ-KP12NA`
- `MSXY-FN10VE` (https://github.com/echavet/MitsubishiCN105ESPHome/discussions/368)
- 'MSXY-FN10VE R2', 'MSXY-FN13VE R2','MSXY-FN24VE R2'
- `MSZ-AP20VGK`, `MSZ-AP25VGK`, `MSZ-AP35VGK`, `MSZ-AP42VGK`, `MSZ-AP50VGK`
- `MSZ-AP35VGD2` (https://github.com/echavet/MitsubishiCN105ESPHome/discussions/254)
- `MSZ-AY` series (e.g. `MSZ-AY20`, `MSZ-AY25`, `MSZ-AY35`, `MSZ-AY42`, `MSZ-AY50`)
- `MSZ-EF` series (e.g. `MSZ-EF09NA`, `MSZ-EF15NA`, `MSZ-EF42VE`, `MSZ-EF50VE`)
- `MSZ-FHxxNA`
- `MSZ-FSxxNA`
- `MSZ-FT50VG2`
- `MSZ-GE24NA`
- `MSZ-GL` series (e.g. `MSZ-GL06NA`, `MSZ-GL09NA`, `MSZ-GL12NA`, `MSZ-GL15NA`, `MSZ-GL18NA`, `MSZ-GL24NA`)
- `MSZ-GS12NA`
- `MSZ-HR` series (e.g. `MSZ-HR25VF`, `MSZ-HR35VF`, `MSZ-HR45VF`, `MSZ-HR50VF`)
- `MSZ-LN35VGW`
- `MSZ-SF35VE3`, `MSZ-SF50VE3`
- `PEFY-P32VMA-E2`
- `SEZ-KD25VAQ`
- `SEZ-M50DAL`

## Usage

### Step 1: Building the Control Circuit

Follow the [SwiCago/HeatPump README](https://github.com/SwiCago/HeatPump/blob/master/README.md#demo-circuit) for building a control circuit using either an ESP8266 or ESP32.

### Step 2: Using ESPHome

Add a new device in your ESPHome dashboard. Create a yaml configuration file for the new device using the templates below, and flash to your device. Refer to the ESPHome documentation for guides on how to install ESPHome, add new devices, and flash the initial firmware.

- [Getting Started with ESPHome and HomeAssistant](https://esphome.io/guides/getting_started_hassio)
- [Installing ESPHome Locally](https://esphome.io/guides/installing_esphome)

> [!NOTE]
> This code uses the ESPHome [external components](https://esphome.io/components/external_components.html) integration feature. This means the project is not part of the ESPHome framework, it is an external component not managed by the core ESPHome project.

### Step 3: Configure the board and UART settings

Your ESPHome device configuration file starts with common defaults for ESPHome. To these defaults, add these minimum sections:

#### For ESP32-based Devices

```yaml
esp32:
  board: esp32doit-devkit-v1 #or esp32-s3-devkitc-1
  framework:
    type: esp-idf

uart:
  id: HP_UART
  baud_rate: 2400
  tx_pin: GPIO17
  rx_pin: GPIO16
```

#### For ESP8266-based Devices

```yaml
esp8266:
  board: d1_mini

uart:
  id: HP_UART
  baud_rate: 2400
  tx_pin: 1
  rx_pin: 3
```

### Step 4: Configure the climate component

Add these sections to load the external component, setup logging, and enable the climate entity.

```yaml
# External component reference
external_components:
  - source: github://echavet/MitsubishiCN105ESPHome

# Climate entity configuration
climate:
  - platform: cn105
    id: hp
    name: "My Heat Pump"
    update_interval: 2s # update interval can be adjusted after a first run and logs monitoring

# Default logging level
logger:
  #  hardware_uart: UART1 # Uncomment on ESP8266 devices
  level: INFO
```

#### Adjusting the `update_interval`

An ESPHome firmware implements the esphome::Component interface to be integrated into the Inversion Of Control mechanism of the ESPHome framework.
The main method of this process is the `loop()` method. MitsubishiCN105ESPHome performs a series of exchanges with the heat pump through a cycle. This cycle is timed, and its duration is displayed in the logs, provided the `CYCLE` logger is set to at least `INFO`.

If this is the case, you will see logs in the form:

```
[09:48:36][I][CYCLE:052]: 6: Cycle ended in 1.2 seconds (with timeout?: NO)
```

This will give you a good idea of your microcontroller's performance in completing an entire cycle. It is unnecessary to set the `update_interval` below this value.
In this example, setting an `update_interval` to 1500ms could be a fine tuned value.

### Step 5: Optional components and variables

These optional additional configurations add customization and additional capabilities. The examples below assume you have added a substitutions component to your configuration file to allow for easy renaming, and that you have added a `secrets.yaml` file to your ESPHome configuration to hide private variables like your random API keys, OTA passwords, and Wifi passwords.

```yaml
substitutions:
  name: heatpump-1 # Do not use underscores, which are not fully compatible with mDNS
  friendly_name: My Heatpump 1
```

#### Climate component full example

This example adds support for configuring the temperature steps, adding an icon, and optional climate sensors and controls. These include `compressor_frequency_sensor`, `vertical_vane_select`, `horizontal_vane_select`, `left_vane_select`, and `isee_sensor`; availability depends on the indoor unit. It also supports many of the other features of the [ESPHome climate component](https://esphome.io/components/climate/index.html) for additional customization.

The `remote_temperature_timeout` setting allows the unit to revert back to the internal temperature measurement if it does not receive an update in the specified time range (highly recommended if using remote temperature updates).

`remote_temperature_keepalive_interval` configures the automatic keep-alive that periodically re-sends the external temperature to the heat pump (similar to Kumo Cloud behavior). Default is `20s`. Set to `0s` to disable. See [Methods for updating external temperature](#methods-for-updating-external-temperature) for details.

`debounce_delay` adds a small delay to the command processing to account for some HomeAssistant buttons that may send repeat commands too quickly. A shorter value creates a more responsive UI, a longer value protects against repeat commands. (See https://github.com/echavet/MitsubishiCN105ESPHome/issues/21)

`connection_bootstrap_delay` delays the initial CN105 UART connection sequence (UART init + CONNECT handshake) **after boot**, to ensure the OTA log stream has time to attach. This is useful when troubleshooting cold-boot issues remotely: without a delay, the very first connection logs can be missed because the log client connects a few seconds after reboot. While this delay is active, the component will **not start communication cycles** until the heatpump replies with the connection success packet.

Recommended: start with `10s` and increase (e.g., `30s`) if you still miss early logs. A safety fallback starts anyway after 120s.

`installer_mode` enables an extended CN105 connection handshake (CONNECT command `0x5B`) instead of the standard handshake (`0x5A`). Some indoor units (notably some ducted SEZ variants) may require this to unlock installer/service privileges so that Function Settings (ISU / `hardware_settings`) return real values instead of `0`. Default is `false` for maximum compatibility.

`fahrenheit_compatibility` improves compatibility with HomeAssistant installations using Fahrenheit units. Mitsubishi uses a custom lookup table to convert F to C which doesn't correspond to the actual math in all cases. This can result in external thermostats and HomeAssistant "disagreeing" on what the current setpoint is. Setting this value to `standard` (or `alt` for alternative conversion tables) forces the component to use the same lookup tables, resulting in more consistent display of setpoints. Recommended for Fahrenheit users. (See https://github.com/echavet/MitsubishiCN105ESPHome/pull/298.)

`use_as_operating_fallback` in the `stage_sensor` enables a fallback mechanism for the activity indicator (idle/heating/cooling/etc.). By default, the activity status is based on the compressor running state. When this option is enabled, the system uses an OR logic: it shows active status if the compressor is running OR if the stage sensor indicates activity (not IDLE). This is particularly useful for 2-stage heating systems where the second stage (e.g., gas heating) may be active while the compressor is off. (See https://github.com/echavet/MitsubishiCN105ESPHome/issues/277 and https://github.com/echavet/MitsubishiCN105ESPHome/issues/469)

```yaml
climate:
  - platform: cn105
    id: hp
    name: "${friendly_name}"
    icon: mdi:heat-pump
    visual:
      min_temperature: 10 # Adjust to your unit's min temp. SmartSet units can go to 10C for heating
      max_temperature: 31
      temperature_step:
        target_temperature: 1
        current_temperature: 0.5
    # Fahrenheit compatibility mode - uses Mitsubishi's "custom" unit conversions, set to
    # "standard" (or "alt") for better support of Fahrenheit units in HomeAssistant.
    # Options: "disabled" (default), "standard", "alt"
    fahrenheit_compatibility: "disabled"
    # Timeout and communication settings
    remote_temperature_timeout: 30min
    remote_temperature_keepalive_interval: 20s # Auto re-send external temp (like Kumo)
    update_interval: 2s
    debounce_delay: 100ms
    # Delay the initial UART/CONNECT bootstrap to avoid missing early OTA logs
    connection_bootstrap_delay: 30s
    # Optional: use extended CONNECT handshake (0x5B) for installer/service privileges
    installer_mode: false
    # Various optional sensors, not all sensors are supported by all heatpumps
    compressor_frequency_sensor:
      name: Compressor Frequency
      entity_category: diagnostic
      disabled_by_default: true
    outside_air_temperature_sensor:
      name: Outside Air Temp
      disabled_by_default: true
    vertical_vane_select:
      name: Vertical Vane
      disabled_by_default: false
    # JP split-vane units only. This is the left vertical vane; vertical_vane_select is the right.
    left_vane_select:
      name: Left Vertical Vane
      disabled_by_default: true
    horizontal_vane_select:
      name: Horizontal Vane
      disabled_by_default: true
    isee_sensor:
      name: ISEE Sensor
      disabled_by_default: true
    stage_sensor:
      name: Stage
      # use_as_operating_fallback: false     # set to true for 2-stage systems or if activity indicator is unreliable
      entity_category: diagnostic
      disabled_by_default: true
    sub_mode_sensor:
      name: Sub Mode
      entity_category: diagnostic
      disabled_by_default: true
    auto_sub_mode_sensor:
      name: Auto Sub Mode
      entity_category: diagnostic
      disabled_by_default: true
    # JP diagnostic state: OFF, AUTO, AI_AUTO_HEATING, AI_AUTO_COOLING, or OTHER.
    jp_ai_auto_sensor:
      name: JP AI Auto
      entity_category: diagnostic
      disabled_by_default: true
    input_power_sensor:
      name: Input Power
      disabled_by_default: true
    kwh_sensor:
      name: Energy Usage
      disabled_by_default: true
    runtime_hours_sensor:
      name: Runtime Hours
      entity_category: diagnostic
      disabled_by_default: true
    air_purifier_switch:
      name: Air purifier
      disabled_by_default: true
    night_mode_switch:
      name: Night mode
      disabled_by_default: true
    circulator_switch:
      name: Circulator
      disabled_by_default: true
    airflow_control_select:
      name: Airflow Control
      disabled_by_default: true
    supports:
      # Explicitly control dual setpoint support in the UI/traits
      # Defaults to false when omitted
      dual_setpoint: true
      # You can still specify supported modes as before
      mode: [AUTO, COOL, HEAT, DRY, FAN_ONLY]
      fan_mode: [AUTO, QUIET, LOW, MEDIUM, HIGH]
      swing_mode: ["OFF", VERTICAL]
      # Specify which options to display in horizontal_vane_select dropdown
      # Defaults to all options, including JP ZW positions ←−JP, SPLIT_4-2,
      # SPLIT_2-2-2, and AIRFLOW CONTROL.
      # Example to hide "←→" and "AIRFLOW CONTROL" if not supported by your unit:
      horizontal_vane_mode: ["←←", "←", "|", "→", "→→", SWING]
```

> [!TIP]
> An `update_interval` between 1s and 4s is recommended, because the underlying process divides this into three separate requests which need time to complete. If some updates get "missed" from your heatpump, consider making this interval longer.

#### Logger granularity

This firmware supports detailed log granularity for troubleshooting. Below is the full list of logger components and recommended defaults.

```yaml
logger:
  # hardware_uart: UART1 # Uncomment on ESP8266 devices
  level: INFO
  logs:
    EVT_SETS: INFO
    WIFI: INFO
    MQTT: INFO
    WRITE_SETTINGS: INFO
    SETTINGS: INFO
    STATUS: INFO
    # CN105 connection/bootstrap diagnostics (UART init + CONNECT handshake)
    CN105_CONN: INFO
    CN105Climate: WARN
    CN105: INFO
    climate: WARN
    sensor: WARN
    chkSum: INFO
    WRITE: WARN
    READ: WARN
    Header: INFO
    Decoder: INFO
    CONTROL_WANTED_SETTINGS: INFO
# Swap the above settings with these debug settings for development or troubleshooting
# level: DEBUG
# logs:
# EVT_SETS : DEBUG
# WIFI : INFO
# MQTT : INFO
# WRITE_SETTINGS : DEBUG
# SETTINGS : DEBUG
# STATUS : INFO
# CN105Climate: WARN
# CN105: DEBUG
# climate: WARN
# sensor: WARN
# chkSum : INFO
# WRITE : WARN
# READ : WARN
# Header: INFO
# Decoder : DEBUG
# CONTROL_WANTED_SETTINGS: DEBUG
```

### Step 6: Build the project and install

Build the project in ESPHome and install to your device. Install the device in your indoor unit connected to the CN105 port, and confirm that it powers up and connects to the Wifi. Visit the local IP address of the device, and confirm that you can change modes and temperature setpoints. HomeAssistant should now include a climate entity for your heatpump.

> [!TIP]
> To force an OTA upload via command line without interactive prompts, use:
> `esphome run myfirmware/climate-bedroom-awox.yaml --device <IP_ADDRESS>`

### Step 7: (Optional) Install Mitsubishi Climate Proxy via HACS

This repository also contains a Home Assistant Custom Component that solves the "Auto vs Heat/Cool" UI issue by wrapping your ESPHome entity. It enables a dynamic UI that shows a single temperature slider for HEAT/COOL/AUTO modes and dual sliders only for HEAT_COOL mode.

1.  Open **HACS** > **Integrations**.
2.  Click the three dots in the top right > **Custom repositories**.
3.  Add `echavet/MitsubishiCN105ESPHome` as category **Integration**.
4.  Adding the repository will allow you to find "Mitsubishi Climate Proxy" in the list.
5.  Install **Mitsubishi Climate Proxy** and restart Home Assistant.

#### Configuration (UI Method - Recommended)

1.  Navigate to **Settings** > **Devices & Services**.
2.  Click the **+ ADD INTEGRATION** button at the bottom right.
3.  Search for **Mitsubishi Climate Proxy**.
4.  Follow the on-screen instructions:
    - Select the source ESPHome entity (e.g., `climate.living_room_esphome`).
    - Give your new proxy entity a name (e.g., `Living Room Climate`).
5.  Click **Submit**.

Your new entity (e.g., `climate.living_room_climate`) is created immediately and can be used in your dashboard.

#### Configuration (YAML Method - Legacy)

If you prefer configuration via YAML, add this to your `configuration.yaml`:

```yaml
climate:
  - platform: mitsubishi_climate_proxy
    source_entity: climate.my_esphome_entity # Replace with your actual ESPHome entity ID
    name: "Bedroom Hybrid" # Name for the new wrapper entity
```

## Example Configuration - Minimal

This minimal configuration includes the basic components necessary for the firmware to operate. Note that you need to choose between the ESP32 and the ESP8266 sections to get the correct UART configuration. Utilizes a `secrets.yaml` file to store your credentials.

<details>

<summary>Minimal Configuration</summary>

```yaml
esphome:
  name: heatpump-1
  friendly_name: My Heatpump 1

# For ESP8266 Devices

#esp8266:

# board: d1_mini

#uart:

# id: HP_UART

# baud_rate: 2400

# tx_pin: 1

# rx_pin: 3

# For ESP32 Devices

esp32:
board: esp32doit-devkit-v1
framework:
type: esp-idf

uart:
id: HP_UART
baud_rate: 2400
tx_pin: GPIO17
rx_pin: GPIO16

external_components:

- source: github://echavet/MitsubishiCN105ESPHome

# Climate entity configuration

climate:

- platform: cn105
  name: "My Heat Pump"
  update_interval: 2s

# Default logging level

logger:

# hardware_uart: UART1 # Uncomment on ESP8266 devices

level: INFO

# Enable Home Assistant API

api:
encryption:
key: !secret api_key

ota:
platform: esphome # Required for ESPhome 2024.6.0 and greater
password: !secret ota_password

wifi:
ssid: !secret wifi_ssid
password: !secret wifi_password

# Enable fallback hotspot (captive portal) in case wifi connection fails

  ap:
    ssid: "Heatpump Fallback Hotspot"
    password: !secret fallback_password

captive_portal:

```

</details>

## Example Configuration - Complete

This example includes all the bells and whistles, optional components, remote temperature sensing, reboot button, and additional sensors in HomeAssistant including uptime, the current wifi SSID, and signal strength. Note that you need to choose between the ESP32 and the ESP8266 sections to get the correct UART configuration. Utilizes a `secrets.yaml` file to store your credentials. Comment out or remote features your unit doesn't support (such as the isee sensor or horizontal vane). It doesn't hurt to try them, but if your unit doesn't support that feature then it will be inactive.

<details>

<summary>Complete Configuration</summary>

```yaml
substitutions:
  name: heatpump-1
  friendly_name: My Heatpump 1
  remote_temp_sensor: sensor.my_room_temperature # Homeassistant sensor providing remote temperature

esphome:
  name: ${name}
  friendly_name: ${friendly_name}

# For ESP8266 Devices
#esp8266:
# board: d1_mini
# #uart:
# id: HP_UART
# baud_rate: 2400
# tx_pin: 1
# rx_pin: 3

# For ESP32 Devices
esp32:
  board: esp32doit-devkit-v1
  framework:
    type: esp-idf

uart:
  id: HP_UART
  baud_rate: 2400
  tx_pin: GPIO17
  rx_pin: GPIO16

external_components:
  - source: github://echavet/MitsubishiCN105ESPHome
# refresh: 0s

wifi:
  ssid: !secret ssid
  password: !secret password
  domain: !secret domain

  # Enable fallback hotspot (captive portal) in case wifi connection fails
  ap:
    ssid: "${friendly_name} ESP"
    password: !secret fallback_password

captive_portal:

# Enable logging
logger:
  #  hardware_uart: UART1 # Uncomment on ESP8266 devices
  level: INFO
  logs:
    EVT_SETS: INFO
    WIFI: INFO
    MQTT: INFO
    WRITE_SETTINGS: INFO
    SETTINGS: INFO
    STATUS: INFO
    CN105Climate: WARN
    CN105: INFO
    climate: WARN
    sensor: WARN
    chkSum: INFO
    WRITE: WARN
    READ: WARN
    Header: INFO
    Decoder: INFO
    CONTROL_WANTED_SETTINGS: INFO
# level: DEBUG
# logs:
# EVT_SETS : DEBUG
# WIFI : INFO
# MQTT : INFO
# WRITE_SETTINGS : DEBUG
# SETTINGS : DEBUG
# STATUS : INFO
# CN105Climate: WARN
# CN105: DEBUG
# climate: WARN
# sensor: WARN
# chkSum : INFO
# WRITE : WARN
# READ : WARN
# Header: INFO
# Decoder : DEBUG
# CONTROL_WANTED_SETTINGS: DEBUG

# Enable Home Assistant API
api:
  encryption:
    key: !secret api_key

sensor:
  # Uptime sensor.
  - platform: uptime
    name: Uptime

  # WiFi Signal sensor.
  - platform: wifi_signal
    name: WiFi Signal
    update_interval: 120s

  - platform: homeassistant
    name: "Remote Temperature Sensor"
    entity_id: ${remote_temp_sensor} # Replace with your HomeAssistant remote sensor entity id, or include in substitutions
    internal: false
    disabled_by_default: true
    device_class: temperature
    state_class: measurement
    unit_of_measurement: "°C"
    filters:
      # Uncomment the lambda line to convert F to C on incoming temperature
      #  - lambda: return (x - 32) * (5.0/9.0);
      - clamp: # Limits values to range accepted by Mitsubishi units
          min_value: 1
          max_value: 40
          ignore_out_of_range: true
      - throttle: 30s
    on_value:
      then:
        - logger.log:
            level: INFO
            format: "Remote temperature received from HA: %.1f C"
            args: ["x"]
        - lambda: "id(hp).set_remote_temperature(x);"

ota:
  platform: esphome # Required for ESPhome 2024.6.0 and greater

# Enable Web server.
web_server:
  port: 80

# Sync time with Home Assistant.
time:
  - platform: homeassistant
    id: homeassistant_time

# Text sensors with general information.
text_sensor:
  # Expose ESPHome version as sensor.
  - platform: version
    name: ESPHome Version
  # Expose WiFi information as sensors.
  - platform: wifi_info
    ip_address:
      name: IP
    ssid:
      name: SSID
    bssid:
      name: BSSID

# Create a button to restart the unit from HomeAssistant. Rarely needed, but can be handy.
button:
  - platform: restart
    name: "Restart ${friendly_name}"

# Creates the sensor used to receive the remote temperature from Home Assistant
# Uses sensor selected in substitutions area at top of config
# Customize the filters to your application:
# Uncomment the first line to convert F to C when remote temps are sent
# If you have a fast or noisy sensor, consider some of the other filter
# options such as throttle_average.
climate:
  - platform: cn105
    id: hp
    name: "${friendly_name}"
    icon: mdi:heat-pump
    visual:
      min_temperature: 10 # Adjust to your unit's min temp. SmartSet units can go to 10C for heating
      max_temperature: 31
      temperature_step:
        target_temperature: 1
        current_temperature: 0.5
    # Fahrenheit compatibility mode - uses Mitsubishi's "custom" unit conversions, set to
    # "standard" (or "alt") for better support of Fahrenheit units in HomeAssistant.
    # Options: "disabled" (default), "standard", "alt"
    fahrenheit_compatibility: "disabled"
    # Timeout and communication settings
    remote_temperature_timeout: 30min
    remote_temperature_keepalive_interval: 20s # Auto re-send external temp (like Kumo)
    update_interval: 2s
    debounce_delay: 100ms
    # Various optional sensors, not all sensors are supported by all heatpumps
    compressor_frequency_sensor:
      name: Compressor Frequency
      entity_category: diagnostic
      disabled_by_default: true
    outside_air_temperature_sensor:
      name: Outside Air Temp
      disabled_by_default: true
    vertical_vane_select:
      name: Vertical Vane
      disabled_by_default: false
    horizontal_vane_select:
      name: Horizontal Vane
      disabled_by_default: true
    isee_sensor:
      name: ISEE Sensor
      disabled_by_default: true
    stage_sensor:
      name: Stage
      entity_category: diagnostic
      disabled_by_default: true
    sub_mode_sensor:
      name: Sub Mode
      entity_category: diagnostic
      disabled_by_default: true
    auto_sub_mode_sensor:
      name: Auto Sub Mode
      entity_category: diagnostic
      disabled_by_default: true
    input_power_sensor:
      name: Input Power
      disabled_by_default: true
    kwh_sensor:
      name: Energy Usage
      disabled_by_default: true
    runtime_hours_sensor:
      name: Runtime Hours
      entity_category: diagnostic
      disabled_by_default: true
```

</details>

## Methods for updating external temperature

There are several methods for updating the unit with an remote temperature value. This replaces the heat pump's internal temperature measurement with an external temperature measurement as the Mitsubishi wireless thermostats do, allowing you to more precisely control room comfort and improve energy efficiency by increasing cycle length.

### Automatic Keep-Alive and Configuration Options

When using an external temperature sensor, the heat pump requires periodic updates to maintain the external temperature reference. Without regular updates, the unit may fall back to its internal sensor.

This component includes a **built-in keep-alive mechanism** (similar to how Mitsubishi's Kumo Cloud module works) that automatically re-sends the external temperature at regular intervals. This eliminates the need for manual heartbeat automations in your YAML configuration.

**Configuration options:**

| Option                                  | Default | Description                                                                                 |
| --------------------------------------- | ------- | ------------------------------------------------------------------------------------------- |
| `remote_temperature_timeout`            | `never` | Time without updates before falling back to internal sensor. Recommended: `5min` to `30min` |
| `remote_temperature_keepalive_interval` | `20s`   | Interval for automatic re-sending of temperature to the heat pump. Set to `0s` to disable   | **Example configuration:**

```yaml
climate:
  - platform: cn105
    id: hp
    # ... other options ...
    remote_temperature_timeout: 5min # Fallback to internal sensor after 5 min without HA updates
    remote_temperature_keepalive_interval: 20s # Re-send temperature every 20s (like Kumo does)
```

**How it works:**

1. When Home Assistant sends a temperature value via `set_remote_temperature()`, the value is sent to the heat pump immediately
2. The keep-alive timer starts automatically and re-sends the same value every 20 seconds (configurable)
3. A debounce mechanism prevents flooding the bus if you have existing automations that send updates too frequently
4. If Home Assistant stops sending updates (sensor offline, network issue), the `remote_temperature_timeout` triggers a fallback to the internal sensor

> [!NOTE]
> If you have an existing heartbeat/interval automation in your YAML that periodically calls `set_remote_temperature()`, you can safely remove it - the built-in keep-alive handles this automatically. You may see a warning in the logs if conflicting heartbeat patterns are detected.

### Recommended — Native `remote_temperature_source` binding (no lambda needed)

Since PR [#624](https://github.com/echavet/MitsubishiCN105ESPHome/pull/624), the component supports a **native sensor binding** that eliminates the need for lambda code. Simply declare a Home Assistant sensor and reference it directly in your climate config. The component automatically subscribes to sensor updates and forwards the temperature to the heat pump.

**Step 1:** Declare the Home Assistant sensor (in your sensor section):

```yaml
sensor:
  - platform: homeassistant
    id: ha_remote_temp
    entity_id: sensor.my_room_temperature # Your HA temperature sensor
    internal: true
    # Uncomment the filter and lambda lines to convert F to C on incoming temperature
# filters:
# - lambda: return (x - 32) * (5.0/9.0);
```

**Step 2:** Reference it in the climate config:

```yaml
climate:
  - platform: cn105
    id: hp
    # ... other options ...
    remote_temperature_source:
      sensor_id: ha_remote_temp       # References the sensor declared above
      info:                           # Optional: exposes a text sensor showing the source name
        name: "Remote Temp Source"
    remote_temperature_timeout: 30min
    remote_temperature_keepalive_interval: 20s
```

That's it — no lambda, no `on_value` block, no manual `set_remote_temperature()` call. The component handles everything internally.

> [!TIP]
> The optional `info` sub-key creates a text sensor that displays the name of the source sensor in Home Assistant, making it easy to verify which sensor is providing the remote temperature.

### Alternate — Lambda with a [HomeAssistant Sensor](https://esphome.io/components/sensor/homeassistant.html) through the HomeAssistant API

Creates the sensor used to receive the remote temperature from Home Assistant. Uses sensor selected in substitutions area at top of config or manually entered into the sensor configuration. When the HomeAssistant sensor updates, it will send the new value to the ESP device, which will update the heatpump's remote temperature value.

Customize the filters to your application:

- Uncomment the first line to convert F to C when remote temps are sent.
- If you have a fast or noisy sensor, consider some of the other filter options such as throttle_average.

```yaml
sensor:
  - platform: homeassistant
    name: "Remote Temperature Sensor"
    entity_id: ${remote_temp_sensor} # Replace with your HomeAssistant remote sensor entity id, or include in substitutions
    internal: false
    disabled_by_default: true
    device_class: temperature
    state_class: measurement
    unit_of_measurement: "°C"
    filters:
      # Uncomment the lambda line to convert F to C on incoming temperature
      #  - lambda: return (x - 32) * (5.0/9.0);
      - clamp: # Limits values to range accepted by Mitsubishi units
          min_value: 1
          max_value: 40
          ignore_out_of_range: true
      - throttle: 30s
    on_value:
      then:
        - logger.log:
            level: INFO
            format: "Remote temperature received from HA: %.1f C"
            args: ["x"]
        - lambda: "id(hp).set_remote_temperature(x);"
```

### Alternate - Get external temperature from a networked sensor with a throttle filter

```yaml
sensor:
  - platform: pvvx_mithermometer
    mac_address: "A4:C1:38:XX:XX:XX"
    temperature:
      name: Thermometer
      id: temperature
      device_class: temperature
      state_class: measurement
      filters:
        throttle_average: 90s
      on_value:
        then:
          - lambda: "id(hp).set_remote_temperature(x);"
```

### Alternate - HomeAssistant Action

This example extends to default `api:` component to add a `set_remote_temperature` action that can be called from within HomeAssistant, allowing you to send a remote temperature value to the heat pump. You will need to include an automation in HomeAssistant to periodically call the action and update the temperature with `set_remote_temperature`, or disable remote temperature with `use_internal_temperature`. No longer recommended as the default method of updating remote temperature.

```yaml
api:
  encryption:
    key: !secret api_key
  services:
    - service: set_remote_temperature
      variables:
        temperature: float
      then:
        # Select between the C version and the F version
        # Uncomment just ONE of the below lines. The top receives the temperature value in C,
        # the bottom receives the value in F, converting to C here.
        - lambda: "id(hp).set_remote_temperature(temperature);"
    #        - lambda: 'id(hp).set_remote_temperature((temperature - 32.0) * (5.0 / 9.0));'
    - service: use_internal_temperature
      then:
        - lambda: "id(hp).set_remote_temperature(0);"
```

## Diagnostic Sensors

### Outside Air Temperature

This sensor reads the outdoor unit's air temperature reading, in 1.0 degree C increments. Not all outdoor units support this sensor. Some outdoor units will send an accurate value while the unit is operating, or in heat/cool mode, but will send -63.5C when offline.

```yaml
outside_air_temperature_sensor:
  name: Outside Air Temperature
```

Compatible units (as reported by users):

| Indoor         | Outdoor          | Temperature                        |
| -------------- | ---------------- | ---------------------------------- |
| MSZ-AP25VGD    | MXZ-4F80VGD      | Works                              |
| MSZ-AP35VGD    | MUZ-AP35VG       | Works but reports -63.5C when idle |
| MSZ-AP60VGD    | MUZ-AP60VG       | Works                              |
| MSZ-AP71VGD    | MUZ-AP71VG       | Works but reports -63.5C when idle |
| MSZ-AY35VGKP   | MUZ-AY35VG       | Works                              |
| MSZ-GLxxNA     | MXZ-SM42NAMHZ    | Works                              |
| | MXZ-3C24NA2      | Not working                        |
| MSZ-RW25VG-SC1 | MUZ-RW25VGHZ-SC1 | Works                              |
| MSZ-FSxxNA     | MXZ-4C36NA2      | Works                              |
| | MUZ-FD25NA       | Not working                        |
| MSZ-LN35       | MUZ-LN35         | Not working                        |
| MSZ-LN50       | MXZ-2F53VFHZ     | Works                              |
| MSZ-KT25       | MXZ-2F53VFHZ     | Works                              |
| MSZ-LNxx       | MXZ-4F83VFHZ     | Works                              |
| MSZ-AP20VGK    | MXZ-4F83VF       | Works                              |
| MSZ-FT50VG2    | MUZ-FT50VG       | Works                              | ### Auto and Stage Sensors

The below sensors were added recently based on the work of others in sorting out other messages and bytes. The names are likely to change as we work to determine exactly what the units are doing.

```yaml
stage_sensor:
  name: Stage Sensor
sub_mode_sensor:
  name: Sub Mode Sensor
auto_sub_mode_sensor:
  name: Auto Sub Mode Sensor
jp_ai_auto_sensor:
  name: JP AI Auto Sensor
```

- `stage_sensor` is the actual fan speed of the indoor unit. This is called stage in some documentation. Reported speeds include `IDLE`, `LOW`, `GENTLE`, `MEDIUM`, `MODERATE`, `HIGH` and `DIFFUSE`, named using Mitsubishi documentation conventions.

- `auto_sub_mode_sensor` indicates what actual mode the unit is in when in AUTO. Common modes include `AUTO_OFF`, `AUTO_COOL`, `AUTO_HEAT`, and `AUTO_LEADER`. Newer units may report `AUTO_INACTIVE`, `AUTO_IDLE`, or `AUTO_ACTIVE`. JP units use `JP_NON_AUTO` for non-automatic modes and `JP_AUTO_HEATING` / `JP_AUTO_COOLING` for the direction the unit chose; `auto_direction_sensor` reports the same information for values outside this table.

- `jp_ai_auto_sensor` is a JP diagnostic sensor derived from the raw operating-mode byte, which is how the official Mitsubishi clients identify AI Auto. It reports `OFF`, `AUTO`, `AI_AUTO_HEATING`, `AI_AUTO_COOLING`, or `OTHER`. Raw mode `0x19` is auto-heating and `0x1B` is auto-cooling; both also appear as plain `AUTO` on the climate entity.

- `auto_direction_sensor` reports the direction the unit picked while running an automatic mode: `AUTO_HEATING`, `AUTO_COOLING`, or `NONE`. It is decoded from the `0x09` response and works on units whose value is not in the `auto_sub_mode_sensor` table.

- `profile_sensor` reports the model string and the capability bytes the indoor unit publishes during the handshake, for example `MSZZ***9025* C9=DF CD=1FD1 D0=EF`. Use it to confirm which optional features a given unit actually advertises.

- `sub_mode_sensor` indicates additional detail on the current behavior of the unit. The Sub Modes are:
  - `NORMAL` - the unit is in an active mode (heat, cool, dry, etc.) and is either running, or waiting to run
  - `PREHEAT` - a cold-climate feature that electrically preheats the compressor windings prior to start of operation
  - `DEFROST` - a cold climate behavior that runs a short AC cycle during heating mode to melt ice from the coils
  - `STANDBY` - unit is off, or has been put into a "sleep" state through AUTO operation on another indoor unit

Some examples of how these all fit together: Unit 1 is in AUTO set to 20C and Unit 2 is in AUTO and set to 20C. Unit 1 senses that the room is 24C and tries to enter `AUTO_COOL`. If Unit 2 wants to heat the room it is in, it will enter `STANDBY` (and in the case of a few units tested, this mean it will go to "sleep" as if it is off, but not really be off) making Unit 1 enter `AUTO_LEADER` sub mode. With ESPHome 2026.3.0 or newer, `DEFROST` is exposed to HA as the `defrosting` climate action. The other sub-modes are not currently mapped to HA climate actions.

### JP ZW-Series Airflow Controls

JP ZW-series captures confirm independent right and left vertical vanes. Configure `vertical_vane_select` for the right vane and `left_vane_select` for the left vane. The extended horizontal-vane map includes `←−JP`, `SPLIT_4-2`, and `SPLIT_2-2-2`. The airflow-control map is `NORMAL`, `INDIRECT` (風よけ / avoid), `DIRECT` (風あて), and `MURANASHI` (むらなし / even spread); `NORMAL` means no sensor-directed airflow.

The left vane is written through a separate SET frame (subtype `0x33`), not through the main settings frame. Payload 15 of the main frame is the command-origin marker and is always sent as `0x41` for local control.

Readback for these values is capture-confirmed. Write positions match the official Mitsubishi encoders, but validate them on the target hardware before relying on them in unattended automation.

### Air Clean on JP R-Series Units

On the JP R-series (verified on MSZ-R2225), the remote's air-clean button is **operating mode `0x07`**, which this component exposes as the standard `FAN_ONLY` climate mode. Selecting `FAN_ONLY` produces a settings readback byte-identical to pressing the button, including the fan stage. There is no separate switch to configure.

These units have no separate fan-only button on the remote — its modes are cool, heat, dry and air clean — so `FAN_ONLY` and air clean are the same thing there.

Do **not** use `air_purifier_switch` for this: R-series units do not answer subtype `0x42` at all, so that switch can never read back a state on them.

### JP Comfort and Sensing Controls

These optional entities implement fields that the official Mitsubishi clients encode. Each one refuses to send a command if the unit's capability profile says the model does not have the feature; when no profile is received, the control stays usable.

```yaml
climate:
  - platform: cn105
    # ... your existing config ...
    energy_saving_switch:
      name: Energy Saving
      disabled_by_default: true
    target_humidity_number:
      name: Dehumidification Target
      disabled_by_default: true
    long_airflow_switch:
      name: Long Airflow
      disabled_by_default: true
    stopped_sensing_switch:
      name: Stopped State Sensing
      disabled_by_default: true
    thermal_image_switch:
      name: Thermal Image
      disabled_by_default: true
    buzzer_button:
      name: Beep
      entity_category: config
      disabled_by_default: true
    auto_direction_sensor:
      name: Auto Direction
      entity_category: diagnostic
      disabled_by_default: true
    profile_sensor:
      name: Model Profile
      entity_category: diagnostic
      disabled_by_default: true
```

- `energy_saving_switch` is the persistent 節電 energy-saving mode. It is not Peak Cut.
- `target_humidity_number` is the dehumidification target, 40-70 % floored to 10 % steps. Units with a Weak/Standard/Strong remote display map those to 60/50/40.

  The same byte means different things across families, so this control has a model flag:

  ```yaml
  target_humidity_number:
    name: "Dehumidification Target"
    settable_in_all_modes: true   # JP ZW family only
  ```

  On the **ZW family** it is a real percentage target and the unit's own remote accepts it
  while cooling or heating — set the flag. On the **R family** it is the 3-step dry
  strength and only means anything in DRY, so leave the flag out; requests in other modes
  are then refused with a warning rather than silently ignored. When the flag is absent the
  `CD` capability profile is consulted, and failing that the conservative DRY-only rule
  applies. Verified on an MSZ-ZW2525: 50 % accepted in DRY, and 40 % accepted in COOL once
  the flag is set.
- `long_airflow_switch` is ロング気流 long-throw airflow, a fan extension. It is not High Power.
- `stopped_sensing_switch` enables sensing while the unit is stopped (the thermal/vital sensor path).
- `thermal_image_switch` enables the Move Eye thermal-image feature. Only the on/off state travels over CN105; the image itself is retrieved by Mitsubishi's app from their cloud and is not available to this component.
- `buzzer_button` triggers a single confirmation beep. Handy as a quick end-to-end check
  that the write path reaches the unit — verified audibly on both an MSZ-R2225 and an
  MSZ-ZW2525.
- `unit_activity_sensor` is a plain-language status, and the most useful addition here for
  day-to-day use. It reports one of three values:

  | State | Meaning |
  |---|---|
  | `Running` | Powered on. The climate entity already describes what it is doing |
  | `Cleaning / protection` | **Switched off, but still working** |
  | `Idle` | Off and genuinely doing nothing |

  The middle state is the point. JP units keep running after you switch them off: the
  internal-clean and mould-guard cycle after cooling or drying, the filter self-cleaning
  mechanism, and the periodic fan of the high or low temperature watch. Filter
  self-cleaning is enabled from the factory, so this happens regularly on every unit with
  nothing else to indicate it. Home Assistant otherwise just shows "off".

  A single protocol bit cannot say which of the three is running, so one label covers all
  of them. Confirmed on an MSZ-ZW2525: one press of stop enters the state, a second press
  leaves it.

- `multi_standby_sensor` reports the multi-split standby state, where one indoor unit is
  parked because another on the same outdoor unit wants the opposite mode. It stays false
  on single-split installations, so most people do not need it.
- `stopped_sensing_switch` is **not currently verified**. Writing it produced no readback
  change on the unit tested, while `long_airflow_switch` in the same frame worked, so the
  frame is accepted and this field is not. Left in the component but not recommended.

### Which entities suit which model family

Several of these only mean something on one family, so enabling everything everywhere just
adds clutter:

| Entity | ZW family | R family |
|---|---|---|
| `unit_activity_sensor` | Yes | Yes |
| `energy_saving_switch` | Yes — set by A.I. Auto | Yes — the HYBRID button |
| `target_humidity_number` | Yes, with `settable_in_all_modes: true` | Yes, DRY only |
| `left_vane_select` | Yes | Yes — the remote has both up/down buttons |
| `buzzer_button` | Yes | Yes |
| `auto_direction_sensor` | Yes — A.I. Auto picks a direction | Reads `NONE` in practice |
| `jp_ai_auto_sensor` | Yes | Plain AUTO, so little value |
| `long_airflow_switch` | Yes | Not a documented feature |
| `thermal_image_switch` | Yes, if the model has Move Eye imaging | No |
| `model_profile` | Yes, if captured | No profile captured yet |
| `multi_standby_sensor` | Only on multi-split | Only on multi-split |

### Supplying the model capability profile

Some behaviour depends on capability tables the indoor unit publishes as `PROFILECODE`
frames. On JP units there is currently **no known way to request them over CN105**: an
extended `0x5B` handshake gets no reply, and GETs for `0xC9`, `0xCD`, `0xD0` and `0xD1`
time out on both an MSZ-R2225 and an MSZ-ZW2525. Note those probes use command `0x42`
while the profile frames use `0x7B`, so this shows the request form is wrong rather than
the data being absent — the Wi-Fi adapter plugs into the same port and does obtain it. They
are readable from the adapter's HTTP endpoint. If you have captured them, supply them
here:

```yaml
model_profile:
  c9_6: 0xDF
  c9_9: 0x35
  cd_7: 0x1F
  cd_8: 0xD1
  cd_13: 0x40
  d0_1: 0x1C
  d0_2: 0xEF
```

Only the tables you actually provide are treated as known, so a partial profile never
implies a capability it says nothing about, and a real `PROFILECODE` frame still wins if one
arrives. Two things this corrects on JP ZW units:

- **Room temperature.** When `CD[7] & 0x10` is set the unit regulates on an effective room
  temperature carried in a different byte. Without the profile the component reports the
  legacy byte, which was observed differing by half a degree on a live MSZ-ZW2525.
- **Airflow control.** With the profile the sensor-directed airflow state is read directly;
  without it a legacy heuristic is used which misreports `NORMAL` while the unit is in
  `DIRECT` under A.I. Auto.

Do **not** set `installer_mode: true` on JP units to try to obtain the profile. Neither
family answers the extended handshake as this component sends it, and it costs a 10-second
delay on every boot.

### Raw Protocol Probe

`raw_probe` is a diagnostic-only option for reverse engineering response codes. Codes must be unique. Arbitrary codes use the configured interval and soft timeout; built-in codes reuse normal component polling and packet logs, so the probe interval does not replace their operational cadence.

```yaml
climate:
  - platform: cn105
    # ... your existing config ...
    raw_probe:
      codes: [0x05, 0x10]
      update_interval: 10s
      timeout: 500ms
```

It is also important to note that the Kumo adapter has many more settings that impact the behaviour above (such as thermal fan behaviour) and if you have set these the exact actions the untis take in these modes/submodes/stages is determined by those. Some of these can also be set by remotes and other devices. The setup you have will dictate the exact actions you see. If you have permutations, please share!

### UART Diagnostic Sensors

The following ESPHome sensors will not be needed by most users, but can be helpful in diagnosting problems with UART connectivity. Only implement if you are currently troubleshooting or developing new functionality.

```yaml
sensor:
  - platform: template
    name: "dg_uart_connected"
    entity_category: DIAGNOSTIC
    lambda: |-
      return (bool) id(hp).isUARTReady_();
    update_interval: 30s
  - platform: template
    name: "dg_complete_cycles"
    entity_category: DIAGNOSTIC
    accuracy_decimals: 0
    lambda: |-
      return (unsigned long) id(hp).nbCompleteCycles_;
    update_interval: 60s
  - platform: template
    name: "dg_total_cycles"
    accuracy_decimals: 0
    entity_category: DIAGNOSTIC
    lambda: |-
      return (unsigned long) id(hp).nbCycles_;
    update_interval: 60s
  - platform: template
    name: "dg_nb_hp_connections"
    accuracy_decimals: 0
    entity_category: DIAGNOSTIC
    lambda: |-
      return (unsigned int) id(hp).nbHeatpumpConnections_;
    update_interval: 60s
  - platform: template
    name: "dg_complete_cycles_percent"
    unit_of_measurement: "%"
    accuracy_decimals: 1
    entity_category: DIAGNOSTIC
    lambda: |-
      unsigned long nbCompleteCycles = id(hp).nbCompleteCycles_;
      unsigned long nbCycles = id(hp).nbCycles_;
      if (nbCycles == 0) {
        return 0.0;
      }
      return (float) nbCompleteCycles / nbCycles * 100.0;
    update_interval: 60s
```

## Hardware Settings (Function Settings)

This advanced feature allows you to read and modify the internal "Function Settings" (ISU) of your Mitsubishi unit directly from Home Assistant. These settings control hardware behaviors like auto-restart, temperature sensing location, or static pressure.

### Reference Documentation

These Mitsubishi resources document the function setting codes for various equipment:

- [Function Settings List (PDF)](https://www.mitsubishitechinfo.ca/sites/default/files/Function%20Settings%20List.pdf) - covers a wide range of Mitsubishi equipment models
- [MHK2 Installation Manual (PDF)](https://mylinkdrive.com/viewPdf?srcUrl=http://s3.amazonaws.com/enter.mehvac.com/DAMRoot/Original/10007%5CMHK2_Installation_Manual_2025_Update.pdf) - detailed function code reference
- [MyLinkDrive](https://www.mylinkdrive.com/usa) - Mitsubishi's portal for additional reference materials and documentation

> [!TIP]
> The setting descriptions in the code examples below are based on general documentation. Your specific unit's function setting behavior may differ from what's listed here. Cross-reference with the documentation above for your model.

> [!NOTE]
> This feature depends on your unit's compatibility. If your unit returns only zeros, it likely does not support reading/writing function settings via CN105, or it may require installer/service privileges. Try setting `installer_mode: true` if your unit supports Function Settings but reports `0` values (seen on some SEZ units). The component will automatically detect fully-zero responses and disable the polling to save resources.
> Note that the firmware autor's units do not support theses functions settings. So implementation might not be reliable.

### Configuration

Add the `hardware_settings` block to your configuration. You can choose which codes to expose and customize the labels.

```yaml
climate:
  - platform: cn105
    # ... your existing config ...

    # Configure the update interval for reading settings (default: 24h)
    # These settings rarely change, so a long interval is recommended.
    hardware_settings:
      update_interval: 20s
      list:
        # Code 101: Auto Restart
        - code: 101
          name: "Auto Restart after Power Failure"
          icon: "mdi:restart"
          options:
            1: "ON (Default)"
            2: "OFF"

        # Code 102: Temperature Sensing Source
        # Important for remote temperature control!
        - code: 102
          name: "Temperature Source"
          icon: "mdi:thermometer-check"
          options:
            1: "Indoor Unit (Default)"
            2: "Remote Controller"
            3: "External (CN105/WiFi)"

        # Code 103: Ventilation / Lossnay interaction
        - code: 103
          name: "Ventilation Link"
          options:
            1: "None (Default)"
            2: "With Lossnay"
            3: "Forced"

        # Code 105: Auto Energy Saving
        - code: 105
          name: "Auto Energy Saving"
          options:
            1: "ON (Default)"
            2: "OFF"

        # Code 107: Filter Sign Interval
        - code: 107
          name: "Filter Sign Interval"
          icon: "mdi:air-filter"
          options:
            1: "100 Hours (Default)"
            2: "2500 Hours"
            3: "No Indication"

        # Code 108: Ceiling Height / Static Pressure
        - code: 108
          name: "Ceiling Height Mode"
          icon: "mdi:arrow-expand-vertical"
          options:
            1: "Standard (Default)"
            2: "High Ceiling"
            3: "Low Ceiling"

        # Code 109: Number of Air Outlets (Cassette models only)
        - code: 109
          name: "Air Outlets"
          options:
            1: "4 Directions (Default)"
            2: "3 Directions"
            3: "2 Directions"

        # Code 110: Auto Mode Switching Logic
        - code: 110
          name: "Auto Mode Logic"
          icon: "mdi:sync"
          options:
            1: "Energy Saving (Default)"
            2: "Comfort / Performance"

        # Code 111: Vane Setting (for specific models)
        - code: 111
          name: "Vane Geometry"
          options:
            1: "Standard (Default)"
            2: "Type 1"
            3: "Type 2"

        # Code 117: Defrost Control
        - code: 117
          name: "Defrost Logic"
          icon: "mdi:snowflake-melt"
          options:
            1: "Standard (Default)"
            2: "High Humidity / Frequent"

        # Code 124: Heating Temperature Offset
        - code: 124
          name: "Heating Offset (+2°C)"
          options:
            1: "ON (Default)"
            2: "OFF"

        # Code 125: Fan behavior during Thermo-OFF (Heating)
        - code: 125
          name: "Fan during Thermo-OFF (Heat)"
          icon: "mdi:fan-off"
          options:
            1: "Extra Low (Default)"
            2: "Stop"
            3: "Set Speed"

        # Code 127: Fan behavior during Thermo-OFF (Cooling)
        - code: 127
          name: "Fan during Thermo-OFF (Cool)"
          icon: "mdi:fan-off"
          options:
            1: "Set Speed (Default)"
            2: "Stop"

        # Code 128: System Error Display
        - code: 128
          name: "Error Display on Remote"
          options:
            1: "ON (Default)"
            2: "OFF"
```
## Experimental Features

The following features are considered experimental. They rely on protocol bytes or behaviors that are not officially documented by Mitsubishi and may not work on all unit models. Community feedback is essential to validate and improve them.

### Target Humidity Sensor

Some premium Mitsubishi models (e.g. MSZ-LN series) expose a target humidity value in byte 12 of the `0x02` settings response packet. This value changes automatically when the operating mode is switched via the IR remote (e.g. COOL→70%, DRY→50%, HEAT→40%).

This read-only diagnostic sensor allows you to monitor this value in Home Assistant.

```yaml
climate:
  - platform: cn105
    # ... your existing config ...
    target_humidity_sensor:
      name: Target Humidity
```

The sensor appears in Home Assistant with:
- **Unit**: `%`
- **Icon**: `mdi:water-percent`
- **Category**: Diagnostic
- **Precision**: 0 decimals

> [!NOTE]
> This sensor is **read-only** and **optional**. On units that do not populate byte 12, the value will remain unavailable (the sensor won't publish `0`). If your unit reports valid humidity values, please share your model and observations in [Discussion #649](https://github.com/echavet/MitsubishiCN105ESPHome/issues/649) to help the community validate this feature.

### Split Vane (Dual Motor) Support

Some Mitsubishi wall-mount units feature split vanes with two independent motors. This component supports controlling both motors together via the `vane_type` option in the `supports` block.

There are two split-vane configurations depending on your unit's hardware:

| `vane_type` | Description | Tested on |
|------------|-------------|-----------|
| `standard` (default) | Single motor per vane axis — standard behavior | Most units |
| `split_horizontal` | Dual horizontal (wide) vane motors — both left/right wide-vane motors are synchronized | MSZ-GE24NA (confirmed by [@polskikrol](https://github.com/polskikrol)) |
| `split_vertical` | Dual vertical vane motors — experimental, awaiting community validation | MSZ-FH series (pending) | #### Example: Split Horizontal Vane Configuration

For units with two independent horizontal (wide) vane motors (e.g. MSZ-GE24NA):

```yaml
climate:
  - platform: cn105
    name: "My Heat Pump"
    # ... your existing config ...
    horizontal_vane_select:
      name: Horizontal Vane
    vertical_vane_select:
      name: Vertical Vane
    supports:
      mode: [HEAT_COOL, COOL, HEAT, DRY, FAN_ONLY]
      fan_mode: [AUTO, QUIET, LOW, MEDIUM, HIGH]
      swing_mode: ["OFF", HORIZONTAL, VERTICAL]
      vane_type: split_horizontal  # ← Synchronizes both horizontal vane motors
```

#### Example: Split Vertical Vane Configuration (Experimental)

For units with two independent vertical vane motors (e.g. MSZ-FH series):

```yaml
climate:
  - platform: cn105
    name: "My Heat Pump"
    # ... your existing config ...
    vertical_vane_select:
      name: Vertical Vane
    supports:
      swing_mode: ["OFF", VERTICAL]
      vane_type: split_vertical  # ← Experimental: synchronizes both vertical vane motors
```

> [!WARNING]
> `split_vertical` is experimental and has not yet been validated by community testers. If your unit has dual vertical vane motors, please test and report your findings in [Issue #505](https://github.com/echavet/MitsubishiCN105ESPHome/issues/505).

## Comparison with ESPHome Native `mitsubishi_cn105`

Since ESPHome 2026.4.0, a native `mitsubishi_cn105` component (by [@crnjan](https://github.com/crnjan)) is available directly in the ESPHome core. Both projects implement the same CN105 serial protocol originally reverse-engineered by [SwiCago](https://github.com/SwiCago/HeatPump). This section helps you decide which one fits your needs.

### Feature Comparison

| Feature | This Project (echavet) | Native ESPHome (crnjan) |
|---------|:---------------------:|:----------------------:|
| **Basic HVAC control** (power, mode, fan, temp) | Yes | Yes |
| **Half-degree setpoint** (0.5°C steps) | Yes | Yes — (PR [#15919](https://github.com/esphome/esphome/pull/15919)) |
| **HEAT_COOL / AUTO mode** | Yes — Hybrid dual setpoint | Yes — HEAT_COOL mapping (PR [#15748](https://github.com/esphome/esphome/pull/15748)) |
| **Dual setpoint support** | Yes — Native via `supports: dual_setpoint: true` | No — Single setpoint only |
| **Vertical vane (swing) select** | Yes — 5 positions + SWING | Pending — Draft PR [#15653](https://github.com/esphome/esphome/pull/15653) |
| **Horizontal vane (wide vane) select** | Yes — All 8 positions + SWING | Pending — Draft PR [#15653](https://github.com/esphome/esphome/pull/15653) |
| **Dual/split vane support** | Yes — `vane_type: split_horizontal / split_vertical` | No — Not planned |
| **Remote temperature sensor** | Yes — Built-in keep-alive + debounce + native binding | Pending — Open PR [#15558](https://github.com/esphome/esphome/pull/15558) (lambda-only) |
| **Remote temperature timeout / fallback** | Yes — Configurable auto-revert to internal sensor | No — Manual only |
| **Fahrenheit compatibility** | Yes — Standard + Alt lookup tables | Pending — Draft PR [#15488](https://github.com/esphome/esphome/pull/15488) |
| **Compressor frequency sensor** | Yes | No — Not planned |
| **Input power sensor** | Yes | No — Not planned |
| **Energy (kWh) sensor** | Yes | No — Not planned |
| **Outside air temperature** | Yes | No — Not planned |
| **Operating status / hvac_action** | Yes — Based on compressor state | No |
| **Stage / Sub Mode / Auto Sub Mode** | Yes — Diagnostic sensors | No |
| **Runtime hours sensor** | Yes | No |
| **iSee sensor** | Yes | No |
| **Hardware settings (ISU / Function codes)** | Yes — Read & Write (0x20/0x22 packets) | No — Not planned |
| **Installer mode (0x5B handshake)** | Yes | No |
| **Air purifier / Night mode / Circulator** | Yes — Switches (0x08 packets) | No |
| **Airflow control select** | Yes | No |
| **HACS integration (Climate Proxy)** | Yes — Dynamic single/dual slider UI | N/A (native HA integration) |
| **ESP8266 support** | Yes | Yes |
| **ESP32 (Arduino + IDF)** | Yes | Yes |
| **RP2040 / BK72xx** | No | Yes | ### Architecture & Reliability Comparison

| Aspect | This Project | Native ESPHome |
|--------|:----------:|:------------:|
| **Installation** | `external_components` reference | Zero-config, built into ESPHome core |
| **UART communication** | Non-blocking, byte-by-byte in `loop()` with debounce and retry. Battle-tested across 100+ real units | Non-blocking FSM with `FrameParser`. Clean design but field-tested on fewer configurations |
| **Connection recovery** | Multi-layer: UART reinit fallback for ESP-IDF 5.4.x regressions, auto-reconnect, pending packet queue | State machine with `READ_TIMEOUT` state for retry |
| **Request orchestration** | `RequestScheduler` — prioritized, round-robin multi-packet cycling (settings, room temp, status, timers, HVAC options, standby) | Simple sequential poll: settings → room temp only |
| **Concurrency protection** | Mutex (ESP32) / emulated mutex (ESP8266) on settings writes | Single-threaded state machine (no contention risk) |
| **State management** | Distributed booleans (pragmatic, field-proven) | Formal `enum class State` FSM with validated transitions |
| **Frame parsing** | Inline in main class, overflow-protected (64-byte buffer) | Encapsulated `FrameParser` class, template callback-based (32-byte buffer) |
| **Type safety** | `const char*` parallel arrays (legacy SwiCago pattern) | `enum class` + `std::optional` + `constexpr` lookup |
| **Temperature encoding** | Dual A/B encoding, auto-detect | Dual A/B encoding, auto-detect |
| **Unit test suite** | No — (community-validated) | Yes — Full C++ test coverage |
| **ESPHome API stability** | May require updates on ESPHome major releases | Yes — Maintained by core team, no breaking changes |
| **Binary size** | ~5900 lines C++ (all features included) | ~700 lines C++ (minimal feature set) |
| **Codebase maturity** | 2+ years, 600+ issues/PRs, active community | Released April 2026, rapidly evolving | ### When to Use Which?

**Choose this project** if you need:
-  **Full diagnostic visibility** — compressor frequency, power consumption, energy tracking, operating stages
-  **Advanced remote temperature** — built-in keep-alive, auto-timeout fallback, native sensor binding
-  **Complete vane control** — all positions, dual/split vane support for multi-motor units
-  **Hardware settings (ISU)** — read/write Mitsubishi function codes directly
-  **Dual setpoint** — independent heat/cool targets with the Climate Proxy HACS integration
-  **Energy monitoring** — kWh tracking, input power sensor
-  **Proven reliability** — battle-tested firmware running on hundreds of units for 2+ years

**Choose the native ESPHome component** if you need:
-  **Simplest setup** — 5-line YAML, no `external_components` reference
-  **Core team maintenance** — guaranteed API compatibility with ESPHome updates
- Yes **Unit-tested codebase** — formal state machine, clean architecture
-  **Minimal binary footprint** — ideal for constrained ESP8266 devices
-  **RP2040 / BK72xx** — platform support beyond ESP32/ESP8266

> [!NOTE]
> Both projects use the same underlying CN105 protocol and are compatible with the same Mitsubishi units. You can switch between them at any time by changing your YAML configuration. Your heat pump doesn't care which firmware talks to it.

> [!TIP]
> The native ESPHome component is actively catching up — vane support ([#15653](https://github.com/esphome/esphome/pull/15653)), remote temperature ([#15558](https://github.com/esphome/esphome/pull/15558)), and Fahrenheit ([#15488](https://github.com/esphome/esphome/pull/15488)) are in progress. However, advanced diagnostics and energy sensors are not on its roadmap. Check the [ESPHome changelog](https://esphome.io/changelog/) for the latest status.

## Other Implementations

- [esphome-mitsubishiheatpump](https://github.com/geoffdavis/esphome-mitsubishiheatpump) - The original ESPHome project from which this one is forked.
- [gysmo38/mitsubishi2MQTT](https://github.com/gysmo38/mitsubishi2MQTT) - Direct MQTT controls, robust but with a less stable WiFi stack.
- ESPHome's built-in [Mitsubishi](https://github.com/esphome/esphome/blob/dev/esphome/components/mitsubishi/mitsubishi.h) climate component — Uses IR Remote commands, lacks bi-directional communication.
- ESPHome's native [`mitsubishi_cn105`](https://github.com/esphome/esphome/tree/dev/esphome/components/mitsubishi_cn105) component — CN105 UART support built into ESPHome core since 2026.4.0. See comparison above.

## Reference Documentation

Refer to these for further understanding:

- [ESPHome Custom Sensors](https://esphome.io/components/sensor/custom.html)
- [ESPHome Custom Climate Components](https://esphome.io/components/climate/custom.html)
- [ESPHome External Components](https://esphome.io/components/external_components.html)
- [ESPHome's Climate Component Source](https://github.com/esphome/esphome/tree/master/esphome/components/climate)

---

## Disclaimer

This project is not affiliated with, endorsed by, or associated with Mitsubishi Electric Corporation. "Mitsubishi Electric" and the three-diamond logo are registered trademarks of Mitsubishi Electric Corporation. The use of these trademarks in this project is for identification purposes only, to indicate compatibility with their products.
