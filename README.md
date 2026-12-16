# Outdoor Smart Lighting with False-Trigger Protection

This is a core outdoor lighting node built around a **Sonoff Dual R3**, 220V PIR motion sensors, an intermediate relay, and **ESPHome** firmware.

> **🚧 Project Roadmap (Stage 1 of 3)**
> This release covers the standalone hardware node and its firmware (**Stage 1**). In upcoming updates, I will publish the **Home Assistant** automations that tie all outdoor nodes together into a unified system to filter out false triggers.

---

## 📂 What's Inside `swith_sonoff_dual_r3_esphome/`

Everything required to build and configure the hardware node is located in the `swith_sonoff_dual_r3_esphome/` folder:
* **Wiring Diagram:** A complete schematic combining the Sonoff Dual R3, intermediate relay, manual switch, and PIR sensors into a single unit.
* ✏️ **[Open Editable Schematic in diagrams.net (.drawio)](https://viewer.diagrams.net/?tags=%7B%7D&highlight=0000ff&edit=_blank&layers=1&nav=1#Uhttps%3A%2F%2Fraw.githubusercontent.com%2FSergyiSviderskii%2Foutdoor-lighting-false-trigger-protection%2Fmain%2Fswith_sonoff_dual_r3_esphome%2Fswith_sonoff_dual_r3_esphome_pir.drawio)**
* **Modular ESPHome Firmware:** YAML configuration files assembled via `packages`.
* **Hardware Photos:** Reference photos of the components used to assemble the node: 'swith_sonoff_dual_r3_esphome
/фото/'.

---

## ⚙️ Core Device Logic & Features

1. **Manual & Automatic Control with On-Device Solar Calculation:**
   * Lighting operates in both manual (wall switch) and automatic modes.
   * The target sun elevation angle is calculated **directly on the ESP32** without relying on external server templates.
2. **Dual-Duration Timers (`timer_switch` vs. `timer_button`):**
   * Manual activation and automatic PIR activation use **separate timers**. When turned on manually via a physical switch, the light stays on longer than during brief automatic motion triggers.
3. **Timer Extension via Virtual Button:**
   * Extending the active light duration is handled by pressing the device's virtual button entity (`Control HA`), which resets and carries over whichever timer duration was originally triggered (manual or automatic).
4. **Outward PIR Architecture (False-Trigger Protection):**
   * Because outdoor lighting is highly vulnerable to false triggers (animals, wind, weather), **the PIR sensor does not trigger the relay directly inside the firmware**. Instead, it reports outward to Home Assistant automations, which validate movement across cameras and adjacent zones before sending a command back to turn on the light.
5. **Dual-Mode Operation: Lighting vs. 24/7 Perimeter Security (`Presence activation`):**
   * The firmware includes a centralized **Presence activation** toggle controlled by Home Assistant's presence/geofence automations:
     * **When `ON` (Someone is in the zone):** The node operates as a smart light, activating only when the sun is below the calculated elevation threshold.
     * **When `OFF` (Zone is empty):** The node switches to a **24/7 security mode**—the light never turns on upon motion, and any trigger immediately sends a perimeter alert notification to Home Assistant.
6. **Physical & Virtual Bus Grouping:**
   * Multiple nodes can be linked together into synchronized lighting groups using either a **physical control wire** or a **"virtual cable"** (via Home Assistant automations).
   * In group mode, the lighting duration is governed by a dedicated astronomical timer that automatically calculates the remaining time from the moment of activation until the target morning sun elevation angle. Furthermore, if these virtual sun triggers are left active in Home Assistant, the lighting operates completely autonomously—turning on at dusk and turning off at dawn strictly based on the calculated sun angles.
      
*It is also worth noting that the PIR settings were configured as follows: the timer was set to a medium value, sensitivity was set to maximum, and the device was configured to operate in sunlight—that is, during the daytime.

*To fully reveal how all these features work together as a cohesive system, the project will be rolled out incrementally—upcoming stages will introduce the Home Assistant automations that orchestrate cross-zone filtering, group synchronization, and fault recovery.*

---

## 🚀 Remote Installation via GitHub Packages

Instead of manually copying folders to `/config/esphome/`, you can pull the configuration directly from this repository. Create a new ESP32 device in ESPHome, add your Wi-Fi credentials to `/config/esphome/secrets.yaml`, and paste your `substitutions` and `packages` block below:

```yaml
# swith sonoff dual r3

# Simply omitting a value in the firmware’s "password_ota" (configuration/metadata) does not
# eliminate the empty value—even empty quotation marks still act as a "passport" entry.
# To get rid of it completely, you need to comment it out in the code itself.  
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

---

## 📄 License

This project is licensed under the [MIT License](LICENSE).

