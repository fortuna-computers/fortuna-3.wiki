This is not a real documentation yet, just some ideas I'm throwing around.

Initialization:
1. **BIOS** is loaded and starts running at `0x0`.
2. The **BIOS** loads the **OS** at `0xFC00` (?) and transfers control to it.
3. The **OS** loads **SHELL** at `0x0` (overwriting the **BIOS**).
4. From command, the user can launch other applications. This loads applications at `0x0`, overwriting the **SHELL**.
5. When the program is finished, the **OS** puts **SHELL** back at `0x0`.

The OS contains:
* initialization code (setup interrupts, etc)
* code for launching the SHELL
* code for loading an application, and for relaunching the SHELL after the application is finished

The SHELL contains:
* a REPL
* the REPL interpreter
* common disk commands, such as `ls` and `cd`
* error messages for disk operations
* capacity to launch applications

The applications themselves can take full control of the computer.