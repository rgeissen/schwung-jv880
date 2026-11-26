# CLAUDE.md

Instructions for Claude Code when working with this repository.

## Project Overview

Mini-JV module for Schwung - a ROM-based synthesizer emulator based on mini-jv880.

## Architecture

```
src/
  dsp/
    jv880_plugin.cpp    # Main plugin, patch management, expansion support
    mcu.cpp/h           # H8/532 CPU emulator
    mcu_opcodes.cpp     # CPU instruction implementation
    pcm.cpp/h           # PCM wavetable synthesis
    lcd.cpp/h           # LCD emulation
  ui.js                 # JavaScript UI
  module.json           # Module metadata
  chain_patches/        # Signal Chain presets
```

## Key Implementation Details

### Plugin API

Implements Schwung plugin_api_v1/v2:
- `on_load`/`create_instance`: Loads ROMs, initializes emulator, builds patch list
- `on_midi`: Queues MIDI for emulator thread
- `set_param`: preset, octave_transpose, program_change, next_bank, prev_bank, mode, performance, part, jump_to_expansion, load_user_patch, write_patch_N, write_performance_N, save_nvram
- `get_param`: preset_name, patch_name, octave_transpose, current_patch, bank_name, mode, expansion_list, user_patch_list, state, etc.
- `render_block`: Pulls audio from ring buffer filled by emulator thread

### State Serialization

State is saved/restored via `state` parameter containing JSON:
- mode (Patch/Performance)
- preset, performance, part indices
- octave_transpose
- expansion_index, expansion_bank_offset

**Deferred state restoration**: If state is set before loading completes, it's queued and applied after warmup finishes.

### Expansion ROM Support

- Expansions in `roms/expansions/` with "SR-JV80" in filename (case-insensitive .bin/.BIN)
- Sorted alphabetically by name for consistent ordering
- Auto-unscrambled on first load
- Patch cache (`patch_cache.bin`) speeds subsequent loads
- On-demand loading: expansion data loaded only when patch selected
- Bank pages for >64 patch expansions (select patches 1-64, 65-128, etc.)

### Threading Model

Background thread runs emulator at accelerated rate to fill audio ring buffer. Main thread pulls from buffer during render_block.

### Performance Mode

- Temp performance stored at SRAM offset 0x206a (204 bytes)
- Part data at offset 28 with 22-byte stride per part
- Supports reading/writing part parameters (level, pan, tune, patch, key range, velocity)
- Performances saved to NVRAM Internal slots (0x00b0, 16 slots × 204 bytes)
- Expansion card selection determines which expansion provides Card patches (patchnumber 64-127)

### User Patch Storage

- 64 user patch slots in NVRAM (0x1000-0x6A80)
- Save edited patches via Edit > Save Patch menu
- Load saved patches via Main > User Patches menu
- Patches persist to jv880_nvram.bin via save_nvram

### Jump to Expansion

- Main menu includes "Jump to Expansion" option
- Lists all loaded expansions with patch counts
- Selecting an expansion jumps to its first patch in the unified list
- Provides quick access without scrolling through full patch list

### Mode-Specific UI

- Patch mode: Track buttons 1-4 select tones (LEDs show enabled/selected)
- Performance mode: Track buttons disabled (LEDs off), Step buttons 1-8 select parts
- Encoder macros differ by mode:
  - Patch: Cutoff, Resonance, Attack, Release, LFO Rate, LFO Depth, FX Send, Level
  - Performance: Level, Pan, Coarse Tune, Fine Tune, Key Range Lo/Hi, Velocity Sense/Max

## ROM Requirements

- v1.0.0 ROMs required (1.0.1 causes CPU traps)
- Required files: jv880_rom1.bin, jv880_rom2.bin, jv880_waverom1.bin, jv880_waverom2.bin, jv880_nvram.bin

## Signal Chain Integration

Module declares `"chainable": true` and `"component_type": "sound_generator"` in module.json. Chain presets installed to main repo's `modules/chain/patches/` by install script.

## Live modulation (Pung's `live_mod`)

`get_param("live_mod")` answers, for every tone with a sounding voice, where the newest of its
voices has its TVF cutoff now, in the cutoff knob's units 0..127
(`{"nvram_tone_0_cutofffrequency":56.77,...}`), with the TVF envelope, both LFOs, key follow,
velocity and the control matrix in it, and `"macro_cutoff"` for the macro's anchor tone (Absolute
macro mode only); `{}` while nothing sounds, and always in Performance mode. `jv_live_mod` in
`jv880_plugin.cpp` reads it from the emulated chip and the firmware's SRAM, lock-free, as
`live_voices` does. Measured on the v1.0.0 firmware (the only one this module runs):

- The coefficient: each PCM slot's filter uses `ram2[11]` (15 bits), which `calc_tv(2, ...)` ramps
  toward the firmware's target, the high byte of `ram2[5]` shifted by 7 (the low byte is the
  ramp's speed; target 0xff with speed 0 holds the coefficient). The firmware puts everything
  that moves the cutoff into the target.
- The knob law (`LM_TVF_T`): one note per cutoff value 0..127 with nothing modulating gave
  T = k + 1 up to 39, then steeper (64 -> 79, 85 -> 126, 103 -> 175); identical at notes 36, 60
  and 96, velocity 30 and 100, LPF and HPF, and at resonance 0, 100 and 127 (either mode) below
  its ceiling. Filter mode OFF
  writes 0 (not reported).
- The ceiling (`LM_TVF_CEIL`): the firmware clamps T at 128 at resonance 0, rising to 165 at 127,
  176 with resonance mode on. A voice at its ceiling is as open as every knob value above the
  ceiling's: the knob is reported when it is up there (the same sound), the ceiling's value
  (86 at resonance 0) when modulation carried a lower knob there. Knob values above 103 never
  reach the chip.
- Which tone a voice plays: SRAM 0x146 + 2 * slot holds the SRAM address of the voice's tone
  record (big-endian); in Patch mode the temp patch's tones, 0x35b2 + 84 * tone (the temp patch at
  0x3598). Checked over 1788 sounding-slot readings in random play with voice stealing and five
  tone-switch patterns (all four, tone 2, tones 1+3, tone 4) with a distinct cutoff per tone:
  every slot's target was its pointer's tone's. Performance mode's parts play from 0x2150 + 362 *
  part (the rhythm part's records from 0x2b1c), which the `nvram_tone_*` keys do not edit. The
  record gives the tone's knob (byte 52), resonance (53, bit 7 the mode), filter mode (55, bits
  3-4).
- Which voice is newest: `pcm_t::lm_kon_seq[slot]` takes a running count each time the slot keys
  on (`pcm.cpp`); sounding means both TVA stages above zero (a voice whose envelope has ended
  keeps its key and `ram2[9]`, with `ram2[10]` at 0, until the slot is reused).
- Checked offline (Pung's render-check, the shipping plugin): knob 30 with TVF env depth +40
  rises to the ceiling (86), falls back to exactly 30, `{}` after the release; knob 50 with LFO 1
  depth 40 swings 25..85; knob 100 with the same LFO reads 100 at the top and dips to 61; key
  follow +100 at knob 64 reads 18 at note 36 and 86 at note 84; staggered notes each restart the
  reading (the newest voice), and a released newest note gives way to the latest still sounding.
- The sound is unchanged: the emulator driven without threads (MCU + PCM, fixed MIDI at fixed
  sample counts, 60 note-ons) gives bit-identical output before and after the change; the
  plugin's own renders vary run to run (its emulator thread) in the same range on both builds.

The research harness (a scripted render-check, and research-only get_param keys dumping the MCU
RAM, SRAM and the chip's `ram1`/`ram2`) was never committed: rebuild it to measure a new firmware.
