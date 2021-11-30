To configure Platform IO to support of the ST NUCLEO WL55JC using the STM32Cube framework:

* In ~/.platformio/platforms/ststm32/platform.json, add:

_ "framework-stm32cubewl": {_
    _"type": "framework",_
    _"optional": true,_
    _"owner": "platformio",_
    _"version": "~1.1.0"_
  _},_

*** In ~/.platformio/platforms/ststm32/boards/nucleo_wl55jc.json, add:**
"frameworks": [
  "arduino",
  _"stm32cube",_
  "zephyr"
],

*** Create directory ~/.platformio/packages/framework-stm32cubewl/**

*** Create package.json**
_{_
  _"description": "STM32Cube is a set of tools and embedded software bricks available free of charge to enable fast and easy development on the STM32 platform (STM32CubeWL MCU Firmware Package)",_
  _"keywords": [_
    _"framework",_
    _"hal",_
    _"stm32",_
    _"st"_
  _],_
  _"name": "framework-stm32cubewl",_
  _"version": "1.1.0",_
  _"homepage": "https://github.com/STMicroelectronics/STM32CubeWL"_
_}_