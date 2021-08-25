

### Grbl_ESP32

Use this in you machine definition file


```cpp
// Built in I/O
// https://github.com/bdring/6-Pack_CNC_Controller/wiki/0-10V-Output-Module
#define SPINDLE_TYPE            SpindleType::_10V// default, check actual $Spindle/Type Setting
#define SPINDLE_OUTPUT_PIN      GPIO_NUM_4
#define SPINDLE_FORWARD_PIN     GPIO_NUM_13
#define SPINDLE_REVERSE_PIN     GPIO_NUM_17
```

Trim the pin that goes into the socket labeled 12. This feature is not used on this controller and hinders the boot process.