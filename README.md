# YetAnotherMotionAutomation

A Home Assistant blueprint for motion-activated lighting with cascade effects and dual mode support (evening/night).

[![Open your Home Assistant instance and show the blueprint import dialog with a specific blueprint pre-filled.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2FPierrePetite%2FYetAnotherMotionAutomation%2Fblob%2Fmain%2Fmotion_light_cascade.yaml)

## Features

- **Multiple Motion Sensors** - Use one or more motion sensors (OR logic - any sensor triggers)
- **Multiple Lights with Cascade Effect** - Lights turn on/off sequentially with configurable delay
- **Dual Mode Operation:**
  - **Evening Mode** - Lights stay dimmed, brighten on motion, return to dim after timeout
  - **Night Mode** - Lights stay off, turn on at lower brightness on motion, turn off after timeout
- **Flexible Time Windows:**
  - Fixed time or sunset/sunrise based
  - Configurable offset for sun events (e.g., 30 min after sunset)
- **Optional Illuminance Sensor** - Only activate when it's dark enough
- **Smooth Transitions** - Configurable dim transition time per light
- **Intelligent Timeout** - Timer only starts when ALL motion sensors clear

## Installation

### Option 1: One-Click Import (Recommended)

Click the badge above or use this URL in Home Assistant:

```
Settings → Automations & Scenes → Blueprints → Import Blueprint
```

Paste:
```
https://github.com/PierrePetite/YetAnotherMotionAutomation/blob/main/motion_light_cascade.yaml
```

### Option 2: Manual Installation

1. Download `motion_light_cascade.yaml`
2. Copy to your Home Assistant config folder: `config/blueprints/automation/YetAnotherMotionAutomation/`
3. Restart Home Assistant or reload automations

## Configuration Options

### Sensors

| Option | Description | Default |
|--------|-------------|---------|
| Motion Sensors | One or more motion sensors | Required |
| Illuminance Sensor | Optional light sensor | None |
| Illuminance Threshold | Activation threshold in lux | 50 |

### Evening Mode

| Option | Description | Default |
|--------|-------------|---------|
| Enable Evening Mode | Toggle evening mode | true |
| Start Type | Fixed time or sunset | Fixed time |
| Start Time | When evening mode begins | 18:00 |
| Sunset Offset | Minutes before/after sunset | 0 |
| End Type | Fixed time or sunrise | Fixed time |
| End Time | When evening mode ends | 23:00 |
| Idle Brightness | Brightness when no motion (%) | 20 |
| Motion Brightness | Brightness on motion (%) | 80 |

### Night Mode

| Option | Description | Default |
|--------|-------------|---------|
| Enable Night Mode | Toggle night mode | true |
| Start Time | When night mode begins | 23:00 |
| End Type | Fixed time or sunrise | Fixed time |
| End Time | When night mode ends | 06:00 |
| Motion Brightness | Brightness on motion (%) | 30 |

### Timing & Effects

| Option | Description | Default |
|--------|-------------|---------|
| No Motion Timeout | Seconds until dim/off after last motion | 120 |
| Cascade Delay | Milliseconds between each light | 500 |
| Dim Transition | Seconds for smooth dimming per light | 1 |

## Example Use Cases

### Hallway Lighting
- Evening: Lights at 15%, brighten to 100% on motion
- Night: Lights off, turn on at 20% on motion
- Cascade delay: 300ms for a wave effect down the hallway

### Living Room
- Evening: Ambient lighting at 30%, full brightness on motion
- Use sunset with -30 offset to start before it gets dark
- Multiple motion sensors covering different areas

### Bathroom
- Night mode only (disable evening mode)
- Short timeout (60 seconds)
- Single light, no cascade needed (set delay to 0)

## How It Works

```
┌─────────────────────────────────────────────────────────────┐
│                    EVENING MODE                              │
│  ┌──────────┐    Motion    ┌──────────┐    Timeout         │
│  │  Dimmed  │ ──────────▶  │  Bright  │ ──────────▶ Dimmed │
│  │  (idle)  │              │ (motion) │                     │
│  └──────────┘              └──────────┘                     │
├─────────────────────────────────────────────────────────────┤
│                     NIGHT MODE                               │
│  ┌──────────┐    Motion    ┌──────────┐    Timeout         │
│  │   Off    │ ──────────▶  │    On    │ ──────────▶  Off   │
│  │  (idle)  │              │ (motion) │                     │
│  └──────────┘              └──────────┘                     │
├─────────────────────────────────────────────────────────────┤
│                  OUTSIDE TIME WINDOWS                        │
│                    Automation inactive                       │
└─────────────────────────────────────────────────────────────┘
```

## Troubleshooting

**Automation doesn't trigger:**
- Check if current time is within evening or night mode window
- Verify illuminance sensor reading is below threshold (if configured)
- Ensure motion sensors are correctly configured with device_class: motion

**Lights don't cascade:**
- Verify multiple lights are selected in the correct order
- Check cascade delay is set (default: 500ms)

**Timeout doesn't work correctly:**
- Timer only starts when ALL motion sensors are cleared
- Check if any motion sensor is stuck in "on" state

## License

MIT License - Feel free to use, modify, and share.

## Contributing

Issues and pull requests are welcome!
