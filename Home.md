# Welcome to the syseneg wiki!



### General process for modification
When modifying, you run the backend with full log enable. During a scan the full shadow registers are dumped. You then compare these values with a registers values written for a reference scan extracted from the USB snoop. Then you have to understand each delta and modify code so it emits the right value for each register.

The `analyze/scripts/relog.awk` helps comparison between extracted data and genesys debug output by converting log messages in the same format than produced by the decoding scripts. So a simple diff will show the 'point on interest', ie differents values that must be investigated.


## Adding new devices
### GL124
[GL124 devices](https://github.com/stefdev49/syseneg/wiki/GL124)