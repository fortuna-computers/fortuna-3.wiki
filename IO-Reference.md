# MCU (main control unit)

### Registers

Registers can be read/set with `IN` and OUT `Z80` instructions.

| I/O address | Register | Pourpose |
|-------------|----------|----------|

### OUT operations

| I/O address | Operation name | Pourpose | Data byte |
|-------------|----------------|----------|-----------|
| `0x0`       | `SER_OUT`      | Send a character to the serial port | The character to print |

### IN operations

| I/O address | Operation name | Pourpose | Data byte |
|-------------|----------------|----------|-----------|
| `0x0`       | `SER_IN_SYNC`  | Read a character to the serial port, blocking | The character read |
| `0x1`       | `SER_IN_ASYNC` | Read a character to the serial port, non blocking | The character read, or `0x0` if nothing was read |
