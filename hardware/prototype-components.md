# Prototype Components Register

> Inventory based on components identified so far. Exact module models and electrical specifications remain to be confirmed.

| Component | Identified status | Possible safe demonstration role | Unknowns |
|---|---|---|---|
| ESP32 DevKit V1 | Previously identified platform | Local processing and device control | Board revision, pin allocation and power budget |
| Sound sensor | Owned; model unknown | Detect sound activity/threshold | Module model, analogue/digital output, sensitivity |
| Infrared sensor | Owned; type unknown | Detect nearby object/presence or beam interruption | Reflective vs break-beam, voltage and range |
| Humidity sensor | Owned; model unknown | Environmental observation | DHT11/DHT22/other, temperature support, accuracy |
| LEDs | Mentioned; exact type/count unknown | Basic status indication | Forward voltage/current |
| RGB component | Owned; exact module unknown | Multi-state status indication | Common anode/cathode, pinout and current requirements |
| Relay | Mentioned as prototype component | Switch a low-voltage demonstration load | Channel count, coil voltage, trigger logic, isolation and load rating |

## Safety and interpretation

- Confirm every module's pinout and voltage before wiring.
- Use a suitable regulated supply and common ground where required.
- Begin with low-voltage demonstrations; do not switch mains voltage during initial prototyping.
- Do not connect an unknown relay load.
- Sensor readings can demonstrate perception and event capture, but they do not prove parcel theft, damage, misconduct or a legal violation.
- Keep physical sensor observations separate from parcel custody and regulatory evidence unless a validated, lawful process establishes a defensible relationship.

## Next inventory step

Record the exact model printed on each module, photographs of both sides, operating voltage, output type and available pin labels before producing a wiring plan.
