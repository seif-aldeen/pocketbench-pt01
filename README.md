# PocketBench PT01

**Design & simulation** &nbsp; · &nbsp; [Full case study](https://seif-aldeen.github.io/project.html?id=pocketbench)

## Is the fault in the servo or its input?

Reading a receiver pulse and driving a servo independently let the operator isolate the problem. The same instrument also covers component checks, I²C discovery and UART diagnostics.

[PocketBench PT01 · Enclosure CAD with the display opening, dial and front controls.](https://seif-aldeen.github.io/assets/projects/pocketbench/enclosure.webp) | [PocketBench PT01 · Component placement around the input terminals and rotary encoder.](https://seif-aldeen.github.io/assets/projects/pocketbench/pt01-top.webp) | [Interior of the rear shell showing the mounting features and available board space.](https://seif-aldeen.github.io/assets/projects/pocketbench/rear-shell.webp)
:---: | :---: | :---:
[![PocketBench PT01 · Enclosure CAD with the display opening, dial and front controls.](https://seif-aldeen.github.io/assets/projects/pocketbench/enclosure.webp)](https://seif-aldeen.github.io/assets/projects/pocketbench/enclosure.webp) | [![PocketBench PT01 · Component placement around the input terminals and rotary encoder.](https://seif-aldeen.github.io/assets/projects/pocketbench/pt01-top.webp)](https://seif-aldeen.github.io/assets/projects/pocketbench/pt01-top.webp) | [![Interior of the rear shell showing the mounting features and available board space.](https://seif-aldeen.github.io/assets/projects/pocketbench/rear-shell.webp)](https://seif-aldeen.github.io/assets/projects/pocketbench/rear-shell.webp)

The front panel, circuit board and rear shell are available as separate CAD views. Select **Explore the assembly** in the case study.

## My contribution

I designed the PCB and enclosure, wrote the ESP32 firmware and built an interactive simulator to test the controls before assembling the hardware.

## Engineering decisions

I paired a touchscreen for choosing a test with a rotary encoder for fine adjustments. A dedicated STOP control and timed outputs let the operator end a test without navigating back through the menus.

> Receiver pulse → measurement → display  
> Test settings → timed output → servo

## Validation

I exercised the menus and controls with simulated inputs. Physical measurements, calibration and protection tests are next. The PCB images show the design in KiCad.

**Tools** &nbsp; ESP32 · KiCad · C++ · SPI · I²C · UART · Touchscreen · Rotary encoder

[Portfolio](https://seif-aldeen.github.io/) · [More engineering projects](https://github.com/seif-aldeen)
