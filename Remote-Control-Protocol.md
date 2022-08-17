Remote control can be used to control Fortuna-3 from a serial port. It is mostly used for uploading Fortuna-3 software for testing/debugging.

## Activation

Remote control can be activated at any moment by sending the following sequence of bytes to the UART:

```
FE F0
```

## Protocol

Once in remote control mode, the following commands can be sent to the serial port:

| Command | Parameters | Response | Description |
|---------|------------|----------|-------------|
| `0x01`  | Memory location + file size + file contents | Ok/Error | Uploads a file directly to RAM |
| `0x02`  | None       | Ok/Error | Formats the SD Card |
| `0x03`  | File name + file size + file contents | Ok/Error | Create a file in the SD Card |
| `0xFF`  | None       | None     | Exit remote control mode and resets Fortuna-3 |

The following data objects are sent as parameters or response:

| Data object | Size | Description |
|-------------|------|-------------|
| Memory location | 3 | Memory bank (1 byte) + memory location within bank (2 bytes) |
| File size       | 4 | File size, in bytes |
| File name       | 11 | File name, in FAT format (ex: kernel.bin becomes KERNEL__BIN) |
| File contents   | ? | File contents, can vary in size |
| Ok/Error        | 1 | 0 = ok, for other values see table below |

The following errors can be reported:

| Code | Error |
|------|-------|
| `0`  | No error, operation successful |
| `1`  | Generic error |
| `2`  | File too large |
| `3`  | SD Card access error |
| `4`  | Invalid command |