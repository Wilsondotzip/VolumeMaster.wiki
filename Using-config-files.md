Configuration files are mainly used to bind applications to potentiometers and define the COM port your HAM is connected to. A config file is needed in order to run the HAM software, so make sure your config.yaml file is in the same directory. Config files are written using YAML, here's an example config file.
```YAML
comport: COM4
baudrate: 9600
bytesize: 8
parity: N
stopbits: 1

Mappings:
    ID1:
        Applications: Discord.exe;plex.exe
        VM: Output1 
    ID2:
        Applications:
        VM: Input3

```
You can add as many IDs as you want In any order. Just make sure to seperate grouped applications by using a `;` 
1. `comport:` Defines the COM port to receive  on, number only. Please see [FAQ: How do I know what COM port to use?](#how-do-i-know-what-com-port-to-use)
2. `IDs:` Each ID reperesents a different knob on your HAMixer  Top to bottom -> left to right
3. `Applications` The list of applications bound to each knob. on your HAM device.
4. `VM:` The list of VoiceMeeter inputs and outputs bound to each knob. *Please note that VM support is still experimental and SLOW! we know, we are working to find solutions.*
5. `baudrate:` Defines the baudrate (communication speed) of the software, this **MUST** match the firmware. The default is 9600
6. `bytesize:` Default is 8
7. `parity:` N is for no and Y is for yes. At this point HAM does not use parity
8. `stopbits:` Default is 1