## Using config files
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
    ID2:
        Applications: 

```
You can add as many IDs as you want In any order. Just make sure to seperate grouped applications by using a `;` 
1. `comport:` Defines the COM port to receive  on, number only. Please see [FAQ: How do I know what COM port to use?](#how-do-i-know-what-com-port-to-use)
2. `IDs:` A list that defines which application is bound to which potentiometer. Top to bottom -> left to right on your HAM device. Please note that this option is case sensitive
3. `baudrate:` Defines the baudrate (communication speed) of the software, this **MUST** match the firmware. The default is 9600
4. `bytesize:` Default is 8
5. `parity:` N is for no and Y is for yes. At this point HAM does not use parity
6. `stopbits:` Default is 1
