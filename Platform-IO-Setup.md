To configure Platform IO to support of the ST NUCLEO WL55JC using the STM32Cube framework:

* In ~/.platformio/platforms/ststm32/platform.json, add:
`"framework-stm32cubewl": {  
   "type": "framework",  
   "optional": true,
   "owner": "platformio",
   "version": "~1.1.0" 
 }` 

* In ~/.platformio/platforms/ststm32/boards/nucleo_wl55jc.json, add:
`"frameworks": [
  "arduino",
  "stm32cube",
  "zephyr"
 ],`

* Create directory ~/.platformio/packages/framework-stm32cubewl/

* Create ~/.platformio/packages/framework-stm32cubewl/package.json, add:
`{
  "description": "STM32Cube is a set of tools and embedded software bricks available free of charge to enable fast and easy development on the STM32 platform (STM32CubeWL MCU Firmware Package)",
  "keywords": [
    "framework",
    "hal",
    "stm32",
    "st"
  ],
  "name": "framework-stm32cubewl",
  "version": "1.1.0",
  "homepage": "https://github.com/STMicroelectronics/STM32CubeWL"
}`

* Using other STM32 frameworks as a guide, add supporting ST libraries (BSP, CMSIS, HAL, etc.) to ~/.platformio/packages/framework-stm32cubewl/