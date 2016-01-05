# Welcome to the syseneg wiki!



### General process for modification
When modifying, you run the backend with full log enable. During a scan the full shadow registers are dumped. You then compare these values with a registers values written for a reference scan extracted from the USB snoop. Then you have to understand each delta and modify code so it emits the right value for each register.

## Adding new devices
### GL124
[GL124 devices](https://github.com/stefdev49/syseneg/wiki/GL124)