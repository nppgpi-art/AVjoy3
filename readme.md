# DIY aircraft simulator joystik firmware to STM32F401CCU6 Blackpill

## Used hardware:
### STM32F401CCU6 Blackpill
    > USB device HID class
    > ADC :
        > Hatch function
        > Throttle 1
        > Throttle 2
        > Flaps

### 2x AS5600 Hall-effect digital potentiometer connected by I2C bus (X-Axis, Y-axis measure function)
### 1x shift register 74HC165N connected by SPI bus (buttons function)
    > Killswitch
    > Toggle 1
    > Toggle 2
    > Toggle 3
### 1x shift register 74HC595N connected by SPI bus (leds function) - not realized yet
    > LED1 ... LED8

## Used frameworks, IDE, :
STM32cubeMX 6.16.1
STM32F4xx_HAL_Driver V1.28.3
STM32cube for Visual Studio code v3.0
GCC Compiler

## Used external repositories or drivers:
https://github.com/raulgotor/ams_as5600.git (put it to \AVjoy3\Drivers dir)

## Note: this project is in early stage now. Lot of bugs still in code