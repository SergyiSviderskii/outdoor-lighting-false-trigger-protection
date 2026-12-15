# outdoor-lighting-false-trigger-protection
Fault-tolerant outdoor lighting system (Sonoff Dual R3 / ESPHome + Home Assistant) with relay-isolated 220V PIRs, camera fusion, and blind-spot handoff.


🚧 Project Status: Active / Step-by-Step Release
This repository is being published incrementally. Stage 1 (Hardware wiring & autonomous ESPHome firmware) is now live. Home Assistant cross-zone automations and recovery scripts will be added in upcoming updates.

### Alternative: Remote Installation via GitHub Packages (No Manual File Copying)

Instead of manually copying folders to `/config/esphome/`, you can pull the configuration and custom component directly from this GitHub repository. 

Create a new device in ESPHome, make sure all required keys from `secrets.yaml` are added to your local `/config/esphome/secrets.yaml`, and paste the following configuration:

```yaml
# swith sonoff dual r3 
substitutions:
  hostname: "lighting-street"                     # device name
  friendly_name: "💡 Lighting"                    # custom device name   
  password_ota: " "                               # set the device profile via an over-the-air (OTA) firmware update
# key: ""
  installation_area: "street - house backyard"    # location zone
  current_max: "0.15"                             # protection trip current
  timer_switch: "180000"                          # active duration when activated manually
  timer_button: "30000"                           # timing for automatic lighting activation

  

  
packages:
  lighting-street:
    url: https://github.com/SergyiSviderskii/outdoor-lighting-false-trigger-protection.git
    ref: main
    files:
      - swith_sonoff_dual_r3_esphome/device/common/function/lighting/sonoff_dual_r3_esp32/single.yaml 
      - swith_sonoff_dual_r3_esphome/device/common/function/lighting/sonoff_dual_r3_esp32/general.yaml     
      - swith_sonoff_dual_r3_esphome/device/lighting/general.yaml
    refresh: 1d                                                                # Use 'never' to lock the version, or '1d' to check for updates daily
```
