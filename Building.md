## Installing firmware on Fortuna-3 compute unit

1. Connect the *Programmer interface* on Fortuna-3 to a Raspberry Pi using the [Fortuna connector](https://github.com/fortuna-computers/fortuna-connector) and a flat cable.
2. Build the firmware on the Raspberry Pi:

```
cd compute-unit
make
```

3. Upload the resulting binary to the ATMEGA on the Fortuna-3 board using the Raspberry Pi:

```
make upload
```

4. (optional) To open a serial communication between Fortuna-3 and the Raspberry Pi:

```
make talk
```

## Setup Raspberry Pi

1. Install [Pi OS](https://www.raspberrypi.com/software/) on the SDCard
2. `sudo raspi-config`
  1. To login remotely, configure wi-fi and activate SSH
  2. Enable UART (serial), but disable login via serial
  3. Enable I²C
3. Follow instructions on this page to install SDL for the framebuffer: https://stackoverflow.com/questions/57672568/sdl2-on-raspberry-pi-without-x
4. Download and compile `fortuna-pi` module.

## Emulator / Debugger

To build the emulator / debugger (make sure you have emcc, npm and a JDK-v17 installed):

```
make build-jar
```

This will build a JAR file that contains both the backend and the frontend. The debugger can be run with:

```
java -DprojectPath=PATH_TO_PROJECT_FILE -jar fortuna-3-*.jar
```

The frontend will then be accessible at http://localhost:8025.