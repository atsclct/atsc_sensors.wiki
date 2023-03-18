# This raspberry PICO project include following sensors:
* UART 5V - GPS
* I2C 3.3V - Grove Multi Gas sensor version 2 NO2 + CO + VOC + C2H5OH
* I2C 3.3V - Grove ozone sensor  O3
* I2C 3.3V - SCD41 CO2 + temperature + relative humidity sensor
* UART 5V - SDS001 PM25 + PM10 sensor
* I2C 5V - BME280 temperature + relative humidity + pressure

It automatically saves the measurements in SD card (SPI - 3.3V). Also shows the real time observations on a small OLED (I2C 3.3V - SSD1306). 


![](https://github.com/atsclct/atsc_sensors/blob/main/setup.jpeg)