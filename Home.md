# This raspberry PICO project include following sensors:
* UART 5V - GPS
* I2C 3.3V - Grove Multi Gas sensor version 2 NO2 + CO + VOC + C2H5OH
* I2C 3.3V - Grove ozone sensor  O3
* I2C 3.3V - SCD41 CO2 + temperature + relative humidity sensor
* UART 5V - SDS001 PM25 + PM10 sensor
* I2C 5V - BME280 temperature + relative humidity + pressure


It automatically saves the measurements in SD card (SPI - 3.3V). Also shows the real time observations on a small OLED (I2C 3.3V - SSD1306). 
Note: the calibration for multi gas sensor against temperature and relative humidity is not included in the collect_data_lcd, but functions are provided but not really working (giving wrong values). The measurements of Multi Gas sensor needs further calibration. Current readings are not in PPM. The sensitivity of the multi gas sensor is quite questionable. It was tested with EPA certified NOX measurements, it seems that there is a negative sensitivity from NO2 channel to the calibration NO2, which is quite surprising. Therefore, please be careful with this sensor. I bought two ozone sensors and they do not give the same readings side-by-side. Also it seems that ozone sensor is also sensitive to the NO2. SCD41 gives a very variable observations in a relatively stable lab condition. Therefore, caution is needed to interpret the values of these sensors. PM25 and PM10 readings seem reasonable. Because BME280 sensor is inside the box, its reading does not tell the ambient air condition. Nevertheless, this project provide some interesting measurements. 

Due to its low cost and weight, this package can be balloon-borne for vertical profiles. Some sensitivity tests have been made in a low pressure chamber. The MEMS sensors' readings certainly vary against pressure. With some further calibration against pressure, it could still be useful in the balloon-borne applications, though maintaining workable temperature range for sensors could still be a challenge. 

![](https://github.com/atsclct/atsc_sensors/blob/main/setup.jpeg)