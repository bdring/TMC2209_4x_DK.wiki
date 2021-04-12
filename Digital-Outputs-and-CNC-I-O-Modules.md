## Digital Outputs

The controller has (4) 5V outputs built into the controller. It also has a socket to place a CNC I/O module above those outputs. The built in outputs and the CNC I/O module share the same pins on the ESP32. This means they cannot be used independently. The built in modules were basically provided as a simple free module.
  
With that said, in many cases you can still use (1) or more of the built in digital outputs. If you have a relay module installed, it only uses one I/O pin. If you activate the relay through the firmware, you will energize the relay and you will turn on the corresponding built in 5V output. You could use the (3) other built in 5V outputs for other features. The wiring will be a little tight with a module on top, but you should be able to do it.

### Pinouts

The the ESP32 GPIO pin numbers associated with the connector pins numbers are listed next to the pins on the connector.

<img src="https://github.com/bdring/TMC2209_4x_DK/blob/main/images/output_pin_nums.jpg" width="600">

### Inputs

The built in ones cannot be used as inputs, but the CNC I/O module pins can. The built in output circuit creates a 11k pull down on those pins. The internal pullups are much weaker and won't do anything. As long as your inputs can deal with that pull down, it should work. This is what allows modules like the RS485 to work.

<img src="https://github.com/bdring/TMC2209_4x_DK/blob/main/images/5v_out_schematic.png" width="700">

### RS485 Module Definition

```c++
// RS485 Modbus
// https://github.com/bdring/TMC2209_4x_DK/wiki/Digital-Outputs-and-CNC-I-O-Modules/_edit#rs485-module-definition
#define SPINDLE_TYPE            SpindleType::HUANYANG // default, check actual $Spindle/Type Setting
#define VFD_RS485_TXD_PIN        GPIO_NUM_4
#define VFD_RS485_RTS_PIN        GPIO_NUM_13
#define VFD_RS485_RXD_PIN        GPIO_NUM_17
```

