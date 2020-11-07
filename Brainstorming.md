# Power Supply

* USB-C
* Akku

# Microcontroller
## Espressif ESP32
### ESP32-D0WD
| Field | Value |
|---|---| 
|Herstellernummer| ESP32-D0WD|
|Digi-Key Nummer| 1904-1003-1-ND|
|Mouser Nummer| 356-ESP32-D0WD|
|Digi-Key Preis| 2.85 CHF|
|Mouser Preis| 2.85 CHF|

### ESP32-D0WD-V3
| Field | Value |
|---|---| 
| Herstellernummer| ESP32-D0WD-V3 |
| Mouser Nummer| 356-ESP32-D0WD-V3|
| Mouser Preis| 1.48 CHF|

## STMicroelectronics STM32

https://www.st.com/en/microcontrollers-microprocessors/stm32-wireless-mcus.html#products

### STM32F405RG
| Field | Value |
|---|---| 
| Herstellernummer| STM32F405RGT6W |
| Digi-Key Nummer| 497-18541-ND |
| Digi-Key Preis | 12.25 CHF|

## Comparison Matrix

| Controller | Betriebsspannung | Stromverbrauch (sleep) | Max. Speed | Flash | WiFi | Bluetooth | I2C | SPI | ADC | DAC | Footprint | Preis |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| ESP32-D0WD|||||||||||QFN|2.85|
| ESP32-D0WD-V3|2.3 - 3.6 V||160 or 240 MHz|448 KB ROM / 520 KB SRAM|x|x|2|4|12-bit SAR ADC up to 18 channels|2 x 8 Bit|QFN|1.48|
|STM32F405RGT6W|1.8 - 3.3 V||168 MHz|1 MB|||||||64-LQFP|12.25 CHF|
# Display
250x122, 2.13inch E-Ink raw display panel
# Konnektivität
## Bluetooth
## WiFi
## LoRa
## RFID
# Sensors

## Temperatur

### STS-31 (CHF 2.17)

| Field | Value |
|---|---| 
| Herstellernummer | STS-31-DIS |
| Mouser-Nr. | 403-STS-31-DIS |
| Messgrössen | Temperatur |
| Präzision Temperatur | ± 0.3 °C |
| Messbereich Temperatur | -40.0 °C bis 125.0 °C |
| Interface  | I2C |
| Auflösung | 16 bit |
| Versorgungsspannung | 2.4 V - 5.5 V |
| Versorgungsstrom | 800 μA |
| Montage | SMD/SMT |
| Verpackung/Gehäuse | DFN-8 |
| Betriebstemperatur | -40.0 °C bis 125.0 °C |

### TMP117AIYBGR (CHF 6.15)

| Field | Value |
|---|---| 
| Herstellernummer | TMP117AIYBGR |
| Mouser-Nr. | 595-TMP117AIYBGR |
| Messgrössen | Temperatur |
| Präzision Temperatur | ± 0.1 °C |
| Messbereich Temperatur | -20.0 °C bis 50.0 °C |
| Interface  | I2C |
| Auflösung | 16 bit |
| Versorgungsspannung | 1.8 V - 5.5 V |
| Versorgungsstrom | 3.5-μA, 1-Hz conversion cycle |
| Montage | SMD/SMT |
| Verpackung/Gehäuse | DSBGA-6 |
| Betriebstemperatur | -55.0 °C bis 150.0°C |

## Luftfeuchtigkeit

### HDC1080 (CHF 2.74)

| Field | Value |
|---|---| 
| Herstellernummer | HDC1080DMBR |
| Mouser-Nr. | 595-HDC1080DMBR |
| Messgrössen | Luftfeuchtigkeit / Temperatur |
| Präzision Luftfeuchtigkeit | ± 0.2 % |
| Messbereich Luftfeuchtigkeit | 0.0 % bis 100.0 % |
| Präzision Temperatur| ± 0.2 °C |
| Messbereich Temperatur | 5.0 °C bis 60.0 °C |
| Interface  | I2C |
| Auflösung | 14 bit |
| Versorgungsspannung | 2.7 V - 5.5 V |
| Versorgungsstrom | 1.3 μA |
| Montage | SMD/SMT |
| Verpackung/Gehäuse | WSON-6 |
| Betriebstemperatur | -40.0 °C bis 125.0°C |

### BME280 (CHF 3.65)

| Field | Value |
|---|---| 
| Herstellernummer | BME280 |
| Mouser-Nr. | 262-BME280 |
| Messgrössen | Luftfeuchtigkeit / Temperatur / Druck |
| Präzision Luftfeuchtigkeit | ± 0.3 % |
| Messbereich Luftfeuchtigkeit | 0.0 % bis 100.0 % |
| Präzision Temperatur| ± 1.0 °C |
| Messbereich Temperatur | 0.0 °C bis 65.0 °C |
| Präzision Druck | ± 1.0 hPa |
| Messbereich Druck | 300.0 hPa bis 1100.0 hPa |
| Interface  | I2C / SPI |
| Auflösung | 14 bit |
| Versorgungsspannung | 1.7 V - 3.6 V |
| Versorgungsstrom | 500 nA |
| Montage | SMD/SMT |
| Verpackung/Gehäuse | LGA-8 |
| Betriebstemperatur | -40.0 °C bis 85.0°C |

## Luftdruck

### LPS22HB (CHF 2.58)

| Field | Value |
|---|---| 
| Herstellernummer | LPS22HBTR |
| Mouser-Nr. | 511-LPS22HBTR |
| Messgrössen | Luftdruck |
| Präzision Luftdruck | ± 0.1 hPa |
| Messbereich Luftdruck | 260.0 hPa bis 1260.0 hPa |
| Art des Drucks | Absolut |
| Interface  | I2C / SPI |
| Auflösung | 24 bit |
| Versorgungsspannung | 1.7 V - 3.6 V |
| Versorgungsstrom | 15 μA |
| Montage | SMD/SMT |
| Verpackung/Gehäuse | HLGA-10 |
| Betriebstemperatur | -40.0 °C bis 85.0°C |

### MPL115A1 (CHF 5.50)

| Field | Value |
|---|---| 
| Herstellernummer | MPL115A1 |
| Mouser-Nr. | 841-MPL115A1 |
| Messgrössen | Luftdruck |
| Präzision Luftdruck | ± 1.0 kPa |
| Messbereich Luftdruck | 50.0 kPa to 115.0 kPa |
| Art des Drucks | Absolut |
| Interface  | SPI |
| Auflösung | 10 bit |
| Versorgungsspannung | 2.375 V - 5.5 V |
| Versorgungsstrom | 5 μA |
| Montage | SMD/SMT |
| Verpackung/Gehäuse | LGA-8 |
| Betriebstemperatur | -40.0 °C bis 105.0°C |

### MPL3115A2 (CHF 4.76)

| Field | Value |
|---|---| 
| Herstellernummer | MPL3115A2 |
| Mouser-Nr. | 841-MPL3115A2 |
| Messgrössen | Luftdruck |
| Präzision Luftdruck | ± 0.4 kPa |
| Messbereich Luftdruck | 20.0 kPa to 110.0 kPa |
| Art des Drucks | Absolut |
| Interface  | SPI |
| Auflösung | 10 bit |
| Versorgungsspannung | 1.95 V - 3.6 V |
| Versorgungsstrom | 2 μA |
| Montage | SMD/SMT |
| Verpackung/Gehäuse | LGA-8 |
| Betriebstemperatur | -40.0 °C bis 85.0°C |

## Luftqualität

### BME680 (CHF 12.26)

| Field | Value |
|---|---| 
| Herstellernummer | BME680 |
| Mouser-Nr. | 262-BME6801 |
| Messgrössen | Luftfeuchtigkeit / Temperature / Luftdruck, P/H/T/Gas |
| Interface  | I2C / SPI |
| Versorgungsspannung | 1.70 V - 3.6 V |
| Versorgungsstrom | 0.09 mA bis 12 mA |
| Montage | SMD/SMT |
| Verpackung/Gehäuse | LGA-8 |
| Betriebstemperatur | -40.0 °C bis 85.0°C |

### BME680 (CHF 12.26)

| Field | Value |
|---|---| 
| Herstellernummer | CCS811B-JOPR5K |
| Mouser-Nr. | 985-CCS811B-JOPR5K |
| Messgrössen | eCo2 / eTVOC |
| Messbereich eCo2 | 400 ppm up to 29’206 ppm |
| Messbereich eTVOC | 0 ppb up to 32’768 ppb |
| Interface  | I2C |
| Versorgungsspannung | 1.80 V - 3.3 V |
| Versorgungsstrom | 26 mA |
| Montage | SMD/SMT |
| Verpackung/Gehäuse | LGA-10 |
| Betriebstemperatur | -40.0 °C bis 85.0°C |

### BME680 (CHF 12.26)

| Field | Value |
|---|---| 
| Herstellernummer | MICS-6814 |
| Mouser-Nr. | 523-MICS-6814 |
| Messgrössen | Carbon Monoxide (CO) (and others) |
| Messbereich Carbon Monoxide (CO) | 1 ppm - 1000 ppm |
| Interface  | Analog |
| Versorgungsspannung | 4.90 V - 5.10 V |
| Versorgungsstrom | 32 mA |
| Montage | SMD/SMT |
| Verpackung/Gehäuse | LGA-10 |
| Betriebstemperatur | -30.0 °C bis 85.0°C |

### SGP30

TODO

## Staub

### GP2Y1010AU

## Licht

### LTR329ALS

## Sound

## Beschleunigung

# Gehäuse