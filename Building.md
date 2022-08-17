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

## Emulator / Debugger

To build the emulator / debugger (make sure you have emcc, npm and a JDK-v17 installed):

```
cd debugger
./build.sh
```