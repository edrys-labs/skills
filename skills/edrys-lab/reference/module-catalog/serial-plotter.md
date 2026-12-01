# Serial Plotter

<!-- GENERATED:START by tools/build-catalog.mjs, do not edit by hand -->

- **URL:** `https://edrys-labs.github.io/module-serial-plotter/`
- **Source:** https://github.com/edrys-labs/module-serial-plotter
- **Default rooms (`show-in`):** `*`
- **Description:** Plots the serial data that serial-plotter.py --emit sends through the station's terminal (module-pyxtermjs): a line plot of named values, or a radar of angle and distance. https://github.com/edrys-labs/module-serial-plotter
- **Schema read:** 2026-12-01

### Config schema

**`config`**

| Key | Type | Default | Hint |
|-----|------|---------|------|
| `execute` | string | `"execute"` | The execute setting of the terminal (module-pyxtermjs stationConfig) whose output holds the samples |
| `maxPoints` | number | `250` | Line plot: the last samples shown per series |
| `radarRange` | number |  | Radar: the distance of the outer ring; empty fits the data |

### Entry skeleton

Keys with a schema default are set; the others are commented out. Leave a key out unless you need it:
the module may treat a missing key differently from an empty one. Keep `width` and `height`, sized for
this lab: without them the module is 250 × 200px (see [show-in-and-layout.md](../show-in-and-layout.md)).

```yaml
- url: https://edrys-labs.github.io/module-serial-plotter/
  config:
    execute: execute
    maxPoints: 250
    # radarRange: 0  # number
  showInCustom: '*'
  width: full
  height: tall
```

<!-- GENERATED:END -->

## Notes

**For:** a live plot of a station device's serial output: a line plot of named values, or a radar of angle and
distance (an ultrasonic sensor on a servo). It reads no serial port itself: the data comes through the
station's [pyxtermjs](pyxtermjs.md) terminal, where `serial-plotter.py --emit` (in the
`edryslabs/module-pyxtermjs` image) reads the port. Everyone in the station room sees the same plot.

**Only `config` is read**, and every peer needs the same values.

| Key | Note |
|-----|------|
| `execute` | Default `execute`. Must equal the `execute` of the pyxtermjs terminal whose output holds the samples. |
| `maxPoints` | Line plot: the last samples shown per series, default 250. |
| `radarRange` | Radar: distance of the outer ring. Empty fits the data; points beyond a fixed range are not drawn. |

**What the device prints:** one sample per line, like the Arduino IDE serial plotter: `temp:21.5,hum:40`, or
`12 24` (series `value1`, `value2`). With `-t radar`, the first value is the angle (0–180°), the second the
distance: `position:90,distance:42`.

**Example** (from a real lab: compile, upload, then plot a radar on every Execute):

```yaml
- url: https://edrys-labs.github.io/module-pyxtermjs/index.html
  stationConfig:
    server: http://localhost:5000/pty
    execute: execute
    workflow: arduino-avr
    board: arduino:avr:uno
    port: /dev/ttyACM0
    baud: 9600
    script: |
      SKETCH=$(basename $FILE .ino)
      rm -rf $SKETCH && arduino-cli sketch new $SKETCH
      echo $CODE | base64 --decode > $SKETCH/$SKETCH.ino
      (cd $SKETCH && $FILES)
      arduino-cli compile -b $BOARD $SKETCH &&
        arduino-cli upload -b $BOARD -p $PORT $SKETCH &&
        serial-plotter.py --emit -t radar -p $PORT -b $BAUD
    enable:
      teacher: true
      student: true
  showInCustom: station
  width: half
  height: medium
- url: https://edrys-labs.github.io/module-serial-plotter/
  showInCustom: station
  width: full
  height: tall
```

**Pitfalls:**

- Without `--emit`, `serial-plotter.py` draws the plot as text in the terminal and this module stays at
  *Waiting for data*.
- Show it in the same room as the terminal (messages are room-scoped), and set `showInCustom: station`; its
  default `show-in` is `*`.
- `--emit` needs an `edryslabs/module-pyxtermjs` image from December 2026 or later (`:latest`, or `:esp32`
  for ESP32 boards).
- Someone who joins later starts with an empty plot. For a radar one sweep fills it again; for a line plot
  only new samples are shown.
- Ctrl+C in the terminal stops the plotter; the module then shows *Plotter stopped*.
