# Athom Smart Plug V3 with ESPHome and Solar Manager

Keep ESPHome on your Athom Smart Plug V3 and let Solar Manager read its power consumption. This project adds a small set of Tasmota-compatible HTTP commands to ESPHome’s built-in web server. The plug still runs ESPHome, and you can keep using its web interface and native API.

> [!WARNING]
> **Experimental firmware. Use at your own risk.** Uploading this configuration replaces the firmware on your plug. Keep a copy of your working configuration and disconnect the appliance before updating. The HTTP commands can switch the relay without a password. Use a trusted local network and keep port 80 off the public internet.

## Hardware and prerequisites

- [Athom Smart Plug V3, Swiss edition (CH)](https://www.swiss-domotique.ch/en/wall-plugs/esphome-wifi-plug-in-swiss-format) with the ESP32-C3 and ESPHome firmware. Other models and hardware revisions are unverified.
- A computer with Git and the [ESPHome CLI](https://esphome.io/guides/installing_esphome/). The YAML requires ESPHome 2025.7.0 or later and was validated with 2026.8.1.
- A plug that accepts ESPHome over-the-air (OTA) updates. Both the computer and Solar Manager need network access to the plug.

## Build and upload

1. Follow the plug’s initial ESPHome setup to connect it to Wi-Fi. Find its IP address in your router’s device list. Open it in a browser, for example `http://192.168.1.50/`, and confirm that the ESPHome status page loads.
2. Clone the whole repository. The [firmware configuration](athom-smart-plug.yaml) loads the [custom component](components/tasmota_api/) from the local `components` directory.

   ```sh
   git clone https://github.com/tloetscher14/EspHomeTasmota.git
   cd EspHomeTasmota
   ```

3. Review `athom-smart-plug.yaml` before flashing. Check the relay startup behavior and the `current_limit` setting against your plug’s label. The YAML value of `16` does not establish the rating of the Swiss model.

   **Using Solar Manager without a native ESPHome client?** Uncomment `reboot_timeout: 0s` under the existing `api:` section. Solar Manager uses HTTP, so its requests do not prevent ESPHome’s [default reboot after 15 minutes without a native API client](https://esphome.io/components/api/).

4. Replace the example IP below with your plug’s address. Run the commands in the same terminal. If validation fails, resolve the reported errors before uploading.

   ```sh
   PLUG_IP=192.168.1.50
   esphome config athom-smart-plug.yaml
   esphome run athom-smart-plug.yaml --device "$PLUG_IP"
   ```

5. Wait for the build, OTA upload, and reboot to finish. Once the plug reconnects, press Ctrl+C to exit the log viewer. Check that the status page loads again.

## Verify the plug

Run these read-only checks in the same terminal, or open the URLs in a browser after replacing `$PLUG_IP` with the actual address.

```sh
curl "http://$PLUG_IP/cm?cmnd=Power"
curl "http://$PLUG_IP/cm?cmnd=Status%2010"
```

The first request should return `{"POWER":"ON"}` or `{"POWER":"OFF"}`. In the second response, look for **`StatusSNS.ENERGY.Power`**. This is the measured power in watts, rounded to a whole number. The default configuration averages readings over 10 seconds and reports values below 3 W as zero.

## Add the plug to Solar Manager

1. In Solar Manager, add a device and select **Tasmota Flashed**.
2. Enter the plug’s IP address if prompted. Allow time for discovery and the first reading.
3. Compare the wattage in Solar Manager with the ESPHome status page. If the plug is missing, check that Solar Manager can reach the plug on TCP port 80 and that `http://<plug-ip>/cm?cmnd=Status%200` returns JSON.

A DHCP reservation helps Solar Manager find the plug again after a restart.

## Supported commands

The [HTTP handler](components/tasmota_api/tasmota_api.cpp) accepts the following commands at `/cm?cmnd=...`. Commands are case-insensitive. Encode spaces as `%20` in URLs.

| Command | Result |
| --- | --- |
| `Status 0` | Basic device information, relay state, and power in watts |
| `Status 10` | Tasmota-style sensor response containing the power reading |
| `Power` | Current relay state |
| `Power On` | Switches the outlet on |
| `Power Off` | Switches the outlet off |

**Measurement limits.** Only active power comes from the power sensor in this HTTP response. The handler assumes 230 V, estimates current from power, and copies active power into apparent power. Power factor, reactive power, and energy totals are fixed placeholders. Use the ESPHome sensors for energy tracking.

Other commands return `{"Error":"Unsupported command"}` with HTTP 200. Check the response body when testing another integration.
