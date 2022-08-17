Remote control can be used to control Fortuna-3 from a serial port. It is mostly used for uploading Fortuna-3 software for testing/debugging.

## Activation

Remote control can be activated at any moment by sending the following sequence of bytes to the UART:

```
FE F0 34 4A
```

## Protocol

Once in remote control mode, the following commands can be sent to the serial port:

| Command | Parameters | Response | Description |
|---------|------------|----------|-------------|
| `0xFF`  | None       | None     | Exit remote control mode and resets Fortuna-3 |