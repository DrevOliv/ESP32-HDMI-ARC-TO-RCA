# ESP32 HDMI ARC to RCA

An open-source board that takes the audio from a TV's HDMI ARC port and turns it into analog stereo on two RCA jacks, so you can connect a modern TV to an ordinary amplifier or a pair of active speakers.

An ESP32-C6 controls the board. It can also act as an audio source itself, so the same RCA outputs can play either the TV or audio streamed to the ESP32.

> [!WARNING]
> **Work in progress.** The schematic is still being drawn, the PCB is not laid out, and there is no firmware yet. Nothing here has been built or tested, so please don't order boards from these files.

## How it works

```mermaid
flowchart LR
    TV["TV<br/>HDMI ARC"] -->|S/PDIF| RX["PCM9211<br/>receiver + source switch"]
    ESP["ESP32-C6<br/>DevKitC-1"] -->|I2S| RX
    RX -->|I2S| DAC["PCM5122<br/>stereo DAC"]
    DAC --> RCA["RCA<br/>left + right"]
    ESP -.->|I2C control| RX
    ESP -.->|I2C control| DAC
```

1. **Input:** the TV sends S/PDIF audio over the ARC pin of the HDMI connector. The signal is terminated, ESD protected and AC coupled into the PCM9211.
2. **Source selection:** the PCM9211 recovers the clock and audio from the S/PDIF signal. It also accepts I2S from the ESP32, and passes one of the two sources on to the DAC.
3. **Output:** the PCM5122 converts the selected I2S stream to analog, which goes through an RC filter to the RCA jacks.

The design is for stereo PCM. The board has no Dolby or DTS decoder, so the TV's audio output should be set to PCM.

## Main components

| Part | Role |
| --- | --- |
| ESP32-C6-DevKitC-1 | Control and optional audio source, plugs into two 1x16 sockets |
| PCM9211 | S/PDIF receiver and audio source switch, with a 24.576 MHz crystal |
| PCM5122 | Stereo DAC with line-level output |
| AP2127K-3.3 | 3.3 V regulator for the audio circuitry |

The board runs from 5 V supplied by the DevKit's `5V` pin, so powering the DevKit over USB powers everything.

## ESP32 pin map

| GPIO | Signal | Connected to |
| --- | --- | --- |
| 0 | I2C SCL | PCM9211 and PCM5122 |
| 1 | I2C SDA | PCM9211 and PCM5122 |
| 2 | `ERROR/INT0` | PCM9211 |
| 3 | `NPCM/INT1` | PCM9211 |
| 11 | `RST` (active low) | PCM9211 |
| 18 | I2S data | PCM9211 `MPIO_C3` |
| 19 | I2S LRCK | PCM9211 `MPIO_C2` |
| 20 | I2S BCLK | PCM9211 `MPIO_C1` |
| 21 | I2S MCLK | PCM9211 `MPIO_C0` |
| 22 | `XSMT` soft mute (low = muted) | PCM5122 |

### Notes for firmware

- **I2C addresses (7-bit):** PCM9211 is `0x40`, PCM5122 is `0x4C`.
- **Mute:** `XSMT` has a pull-down, so the DAC stays muted until the firmware drives GPIO 22 high.
- **Selecting the source:** write PCM9211 register `0x6B`:

| Source | Value |
| --- | --- |
| TV (ARC) | `0x11` |
| ESP32 | `0x44` |

## Project status

- [x] Main parts selected
- [x] First schematic pass for power, S/PDIF receiver, DAC and ESP32 socket
- [ ] Finish the HDMI connector wiring, including ground and CEC to the ESP32
- [ ] Choose the remaining parts and footprints
- [ ] PCB layout (4 layers)
- [ ] Firmware
- [ ] Build and test a prototype

CEC matters because TVs normally expect a CEC handshake before they send any audio over ARC.

## Repository layout

```text
Hardware/   KiCad schematics and PCB
Licenses/   License texts for hardware and firmware
```

Firmware will be added in `Firmware/`.

## Opening the design

The files are made with **KiCad 10**. Clone the repository and open `Hardware/ARC-RCA.kicad_pro`:

```sh
git clone https://github.com/DrevOliv/ESP32-HDMI-ARC-TO-RCA.git
```

| Sheet | Contents |
| --- | --- |
| `ARC-RCA.kicad_sch` | Top level, HDMI and RCA connectors |
| `PowerInput.kicad_sch` | 5 V to 3.3 V regulator |
| `spdif.kicad_sch` | ARC input and PCM9211 |
| `dac.kicad_sch` | PCM5122 and output filter |
| `ESP32-ce-devKitC-1.kicad_sch` | DevKit sockets and I2C pull-ups |

## License

- **Hardware:** [CERN-OHL-P v2](Licenses/Hardware/LICENSE)
- **Firmware:** [MIT](Licenses/Firmware/LICENSE)
