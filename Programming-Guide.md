# Setup

The best way to write code for Fortuna-3 is using the debugger. Once the debugger is [built](https://github.com/andrenho/fortuna-3/wiki/Building), it can be started with:

```sh
java -DprojectPath=PATH_TO_PROJECT_FILE -jar fortuna-3-*.jar
```

Any changes made in the project will reflect immediately in the debugger.

In order to connect the debugger to Fortuna-3 and upload the code, the [Fortuna connector](https://github.com/fortuna-computers/fortuna-connector) must be used. The connections are done as follows:

![fortuna-3-rpi drawio](https://user-images.githubusercontent.com/84652/209134866-274cfa7f-23a0-4e80-8599-aceb743689eb.png)

1. Connect the Fortuna connector to the Fortuna-3 computer.
2. SSH to the Fortuna connector Raspberry Pi, and start the `fortuna3-rpi` application.
3. In a PC, start the debugger, and use the `Remote` tab to connect the Raspberry Pi.

# Project file format

To be able to run the debugger, a project file must be defined. The project file has the following format:

```json
{
  "sdcard": {
    "sizeInMB": 16   /* comment */
  },
  "projects": {
    "bios": {
      "source": "main.z80",
      "address": 0
    }
  }
}
```