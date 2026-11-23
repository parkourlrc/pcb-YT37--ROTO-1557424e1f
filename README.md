# ROTO
- A local-first home automation controller on a custom PCB. It fits behind existing switchboards, runs ESPHome, talks to Home Assistant over the local network with no cloud, and costs under $70 to build.

# Hardware
- NodeMCU (ESP8266) as the controller
- SX1509 I/O expanders for switch inputs and outputs
- Relays to switch the existing appliances
- LM7805 regulator and a 12 V power input, with screw terminals for wiring
- Designed in KiCad

# Files
- `ROTO.kicad_sch` / `ROTO.kicad_pcb`: KiCad schematic and board
- `ROTO_SCH.pdf`: schematic
- `ROTO_PCB.pdf`, `ROTO_PCB_BW.pdf`, `ROTO_PCB_BW_Flip.pdf`: board layouts for printing and fabrication
