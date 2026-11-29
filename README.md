# LED Pattern Sequencer

![GDS build](../../workflows/gds/badge.svg)
![Documentation](../../workflows/docs/badge.svg)

A Tiny Tapeout SKY Wokwi design with four programmable eight-bit LED patterns,
edit preview, and two playback speeds. Configured for two tiles (`1x2`).

- [Open the Wokwi circuit](https://wokwi.com/projects/482017400365844481)
- [Operation, pinout explanation and test procedure](docs/info.md)
- [Project configuration and pin labels](info.yaml)
- [Saved Wokwi diagram](wokwi/diagram.json)

## Controls

| Interface | Function |
| --- | --- |
| `ui[7:0]` | Parallel pattern data; DATA switches 1–8 correspond to bits 0–7 |
| `uo[7:0]` | Eight active-high LED outputs |
| `uio[0]`, `uio[1]` | Edit address low and high bit |
| `uio[2]` | WRITE enable, accepted only when RUN is low |
| `uio[3]` | RUN: high for playback; low for edit/preview |
| `uio[4]` | FAST: high for 4 steps/s, low for 1 step/s at a 128 Hz clock |
| `uio[7:5]` | Unused |
| `clk`, `rst_n` | External 128 Hz clock and active-low reset |

All bidirectional pins are configured as inputs. CONTROL DIP switches 1–5
map to `uio[0:4]`. Switches 6–8 are unused.

## Quick start

1. Start Wokwi and press RESET. This clears all stored patterns.
2. Set RUN and WRITE low. Set the address and eight DATA switches.
3. Wait at least 0.1 seconds, set WRITE high for at least 0.1 seconds,
   then set WRITE low and wait 0.1 seconds before changing address or data.
4. Repeat for all four rows. Try `81`, `42`, `24`, `18` in hexadecimal.
5. With WRITE low, turn RUN on. Toggle FAST to change speed.

RUN off returns to editing and resets playback position; it is not a
hold-position pause. Reset and power loss erase patterns. The displayed
pattern in edit mode is the stored row selected by the address switches.

## How the circuit works

Four banks of eight flip-flops hold the patterns. Each memory bit has a
multiplexer that feeds back its previous value unless the selected bank is
being written. A shared-clock divider generates a playback enable pulse;
a two-bit counter selects one of the four banks. Output multiplexers route
that bank's eight bits to the LEDs. Two-stage synchronizers handle controls;
data must be stable before and during a write.

## Build and submission

GitHub Actions uses `info.yaml` to fetch the digital design from the saved
Wokwi project and build the chip layout. `wokwi/diagram.json` is a versioned
backup, not the source automatically read by that workflow. Editing this
backup alone does not update the fabricated circuit: paste changes into
Wokwi, save there, and keep this backup synchronized before triggering a build.

The simulation clock, switches, resistors and LEDs are external test equipment;
only the logic between the Tiny Tapeout interface blocks becomes chip logic.
The author field is retained from the original repository.

## Validation status

- User reported successful Wokwi simulation.
- The saved diagram matches the generated circuit's components and wiring.
- Generated gate graph previously passed 12,000 randomized clock-cycle checks
  for memory writes, write protection, preview, divider rates and playback wrap.
- A successful GDS/precheck run is still required to establish two-tile fit and
  timing. Passing simulation alone does not establish manufacturing readiness.

After pushing, inspect the documentation and GDS workflows. Submit the new
revision in the Tiny Tapeout app only after the required build checks pass.
