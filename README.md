# Water-Flow-Meter-for-Home-Assistant
YAML for a Water Flow Meter + Temperature for Home Assistant on ESPHome
Water / Shower Flow Sensor
🚿 DIY Smart Shower Monitor (Home Assistant + ESP32)
After searching unsuccessfully for a cheap and neat way to monitor when my shower was running (kids spending forever in there! 😅) and what temperature the water was, I decided to build my own. I'm no expert — feel free to add suggestions — but I wanted to share what I've put together.
Thanks to AI for tidying up my instructions and improving the YAML config! 🙂
✅ What It Does
Detects when the shower is running (on/off)
Measures water flow rate (L/min) and temperature (°C)
Tracks litres used per session and lifetime total
Times how long the shower has been running
Estimates energy used per shower (kWh)
Calculates cost per shower — energy and water separately
Adjustable: All calibration is done from Home Assistant — no reflashing needed!
Automations: Trigger notifications after 10 mins, alerts on high temp, or log daily usage.
🛒 Parts List
Flow & Temp Sensor combo (~£8): https://www.amazon.co.uk/dp/B07WDCVBBH
ESP32 DevKit V1: (38-pin version used here, but any ESP32 works)
3D Printed Case: ESP32 Dev Kit C CP2102 Case (MakerWorld)
Plumbing: JG Speedfit Push-Fit Tap Connectors (15mm × ½") https://www.screwfix.com/.../jg-speedfit-plastic.../29175
Electronics: 50kΩ resistor (for temp sensor) & Pre-wired Dupont connectors
⚙️ How It Works
The sensor fits inline with your 15mm shower pipe using standard JG Speedfit push-fit connectors — no soldering to pipework and no tools needed. Inside the sensor, a hall-effect flow meter counts pulses and a 50k NTC thermistor measures temperature. The ESP32 sends everything to Home Assistant over WiFi via ESPHome.
📋 Step-by-Step Build
1️⃣ Flash the ESP32 First Flash before building to test everything while it's accessible.
Open ESPHome in Home Assistant and create a new device.
Flash using this YAML config:https://pastebin.com/DHd4Jzvh
2️⃣ Print the Case
Use the CP2102 case from MakerWorld.
Tip: Slightly increase box depth so Dupont connectors fit onto the header pins—makes the ESP32 fully removable later!
3️⃣ Wire the Sensors
Flow Sensor: 🔴 Red → 5V | 🟡 Yellow → GPIO27 | ⚫ Black → GND
Temp Sensor: ⚫ Black → GND | ⚫ Other Black → GPIO34
Resistor: Wire a 50kΩ resistor between GPIO34 and 3.3V (this creates the voltage divider).
4️⃣ Tidy & Assemble
Run both cables through a protective sleeve so they exit as one bundle.
Secure with the internal case clamp.
Plug the Dupont connectors onto the ESP32 pins and close the case.
5️⃣ Plumbing Install The sensor has G½" BSP threads. Use the Speedfit 15mm × ½" connectors to install it inline.
⚠️ Important: Make sure the arrow on the sensor body points in the direction of water flow!
🔧 Calibration (No Reflashing Needed!)
The config includes five editable boxes in the Home Assistant UI:
Flow Calibration: Adjust until "Session Litres" matches a measured container.
Temp Offset: Adjust to match a known thermometer.
Cold Inlet Temp: Set based on season (UK approx. 8°C winter / 14°C summer).
Utility Costs: Enter your unit rates for electricity (p/kWh) and water (p/L).
💡 Automation Ideas
Send a phone notification after the shower has been on for X minutes.
Alert if water temperature goes above a set threshold.
Log daily/weekly usage to track habits and costs.
Happy to answer any questions — if anyone improves on this, I'd love to see it! 🛠️
