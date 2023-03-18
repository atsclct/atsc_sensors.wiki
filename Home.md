# This raspberry PICO project include following sensors:
* UART - GPS
* I2C - Grove Multi Gas sensor version 2 NO2 + CO + VOC + C2H5OH
* I2C - Grove ozone sensor  O3
* I2C - SCD41 CO2 + temperature + relative humidity sensor
* UART - SDS001 PM25 + PM10 sensor
* I2C - BME280 temperature + relative humidity + pressure

It automatically saves the measurements in SD card (SPI). Also shows the real time observations on a small OLED (I2C - SSD1306). 


![](https://github.com/atsclct/atsc_sensors/blob/main/setup.jpeg)