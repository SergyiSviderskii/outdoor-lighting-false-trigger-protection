# Outdoor Smart Lighting with False-Trigger Protection

This is a core outdoor lighting node built around a **Sonoff Dual R3**, 220V PIR motion sensors, an intermediate relay, and **ESPHome** firmware.
---

## 📂 What's Inside `swith_sonoff_dual_r3_esphome/`

Everything required to build and configure the hardware node is located in the `swith_sonoff_dual_r3_esphome/` folder:
* **Wiring Diagram:** A complete schematic combining the Sonoff Dual R3, intermediate relay, manual switch, and PIR sensors into a single unit.
* ✏️ **[Open Editable Schematic in diagrams.net (.drawio)](https://viewer.diagrams.net/?tags=%7B%7D&highlight=0000ff&edit=_blank&layers=1&nav=1#Uhttps%3A%2F%2Fraw.githubusercontent.com%2FSergyiSviderskii%2Foutdoor-lighting-false-trigger-protection%2Fmain%2Fswith_sonoff_dual_r3_esphome%2Fswith_sonoff_dual_r3_esphome_pir.drawio)**
* **Modular ESPHome Firmware:** YAML configuration files assembled via `packages`.
* **Hardware Photos:** Reference photos of the components used to assemble the node: `swith_sonoff_dual_r3_esphome/photo/`.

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
      
*It is also worth noting that the PIR settings were configured as follows: the timer was set to a medium value, sensitivity was set to maximum, and the device was configured to operate in sunlight—that is, during the daytime.*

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
## 🧩 Stage 2: Home Assistant Automations & Site Topology

**🚧 Project Roadmap (Stage 2 of 3)** This release introduces the **Home Assistant** automations that orchestrate the ESPHome lighting nodes across the property. All examples are taken from a real-world production setup where physical devices, cameras, and adjacent zones interact to eliminate false triggers.

### 🗺️ Site Lighting Topology
All automation examples in this folder are mapped directly to the property layout schematic:
* **Topology Schematic:** [`home_assistant_automations/example_street_lighting_plan.drawio`](./home_assistant_automations/example_street_lighting_plan.drawio)
* ✏️  **[Open Editable Schematic in diagrams.net (.drawio)](https://viewer.diagrams.net/?tags=%7B%7D&highlight=0000ff&edit=_blank&layers=1&nav=1#Uhttps%3A%2F%2Fraw.githubusercontent.com%2FSergyiSviderskii%2Foutdoor-lighting-false-trigger-protection%2Fmain%2Fhome_assistant_automations%2Fexample_street_lighting_plan.drawio)**
*  Video cameras (Wi-Fi connection) are integrated into Home Assistant via the Frigate application.

### 📂 What's Inside `home_assistant_automations/`

1. **Cross-Zone Handoff & False-Trigger Filtering:** [`examples_automations_ha_device.yaml`](./home_assistant_automations/examples_automations_ha_device.yaml)
   * Demonstrates how individual ESPHome nodes interact with Home Assistant, adjacent PIR zones, and camera person-detection sensors.
   * Implements multi-sensor validation and mid-timer hold logic to prevent false triggers while ensuring seamless lighting handoffs as a person moves from zone to zone.

2. **Group Synchronization & General Street Lighting:** [`example_general_street_lighting.yaml`](./home_assistant_automations/example_general_street_lighting.yaml)
   * Shows how independent outdoor nodes are organized into physical (`front_wire`, `back_wire`) and virtual (`laundry`, `veranda`) lighting groups.
   * Includes astronomical night triggers and double-check command verification (`Second Nudge`) to guarantee state delivery.

3. **Fault Recovery & Presence Synchronization:** [`example_lighting_general.yaml`](./home_assistant_automations/example_lighting_general.yaml)
   * Handles automated state restoration after Home Assistant restarts, power outages, or temporary Wi-Fi dropouts, as well as switching between active lighting and 24/7 perimeter security modes.
   * *Note: This is a real production recovery automation covering both outdoor nodes (example ESPHome: in this repository) and indoor rooms
(example ESPHome: https://github.com/SergyiSviderskii/smart-lighting-freeze-protection/tree/main/lighting_ESPHome)
(example Zigbee: https://github.com/SergyiSviderskii/smart-lighting-freeze-protection/tree/main/lighting_Zigbee). Indoor entity IDs retain their original transliterated names and serve as practical examples of multi-device sequential recovery with 1-second anti-flood delays.*

markdown
* **Sequential Boot Orchestrator:** [`example_system_startup.yaml`](./home_assistant_automations/example_system_startup.yaml)
  * Prevents radio and API congestion after a Home Assistant restart by triggering core subsystems sequentially with 1.5–2 minute delays (`01:30` Heating → `03:00` Water → `05:00` Smart Plugs → `07:00` Lighting).
  * *Scope Note:* Non-lighting subsystems are preserved in this example purely to demonstrate the full boot prioritization sequence.
Используйте код с осторожностью.
Нужно ли также выдать верхнюю часть файла геозон (example_geofence_presence.yaml) отдельным чистым блоком, чтобы точно не осталось никаких следов старых имён или сбитых отступов?
Попробовать без персонализации

## 🌐 Stage 3: Cascading Geofence Presence & Staggered Boot

**✅ Project Roadmap (Stage 3 of 3 — Complete)** This final architectural layer demonstrates how the master presence toggle is automatically driven by multi-tiered geofencing and safely initialized after a server reboot.

### 📂 What's Inside `home_assistant_automations_system_layer/`

1. **Concentric "Matryoshka" Geofence Cascade:** [`example_geofence_presence.yaml`](./home_assistant_automations_system_layer/example_geofence_presence.yaml)
   * Uses nested geographic zones (`Home` → `Electricity/Lighting` → `Water` → `Heating` → `Out of Zone`) with built-in anti-bounce time filters.
   * Entering an inner zone automatically arms all outer layers as a failsafe; leaving an outer zone sweeps and disables inner layers once all users have exited.
   * *Architectural Scope Note:* While this repository focuses on outdoor lighting, the heating, water, and secondary city-zone entities are intentionally preserved in this example to illustrate the complete multi-layered cascade structure. They serve purely as an architectural reference—you do not need to deploy those subsystems to use the lighting setup.I would also like to note that the "beyond_zones" area was implemented intentionally, since Home Assistant reports an entity as "not home" when it is outside of a defined zone.This zone encompasses all other zones, and the zone itself represents the entire globe.

2. **Sequential Boot Orchestrator:** [`example_system_startup.yaml`](./home_assistant_automations_system_layer/example_system_startup.yaml)
   * Prevents Wi-Fi, Zigbee, and ESPHome command storms after a Home Assistant restart by triggering core subsystems sequentially with 1.5–2 minute delays (`01:30` Heating → `03:00` Water → `05:00` Smart Plugs → `07:00` Lighting).
   * *Scope Note:* Non-lighting subsystems are kept in this example strictly to demonstrate the full boot-time prioritization chain

3.  It is also possible to see how these two automations interact with the heating automation: https://github.com/SergyiSviderskii/Smart-Heater-ASUTP/tree/main/example_automationss_ha
---

## 📄 License

This project is licensed under the [MIT License](LICENSE).

