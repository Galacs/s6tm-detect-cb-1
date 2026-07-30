# S6TM Detect Carrier 1

Carrier board 1 for the detect series

## IC List

- ESP32-S3FH4R2 (Main MCU)
- LDL212 (MCU 3v3 LDO)
- MS5607 (Pressure sensor)
- SN65HVD230DR (CAN transceiver)
- WS2812B (RGB addressable led)
- HTU21D (Temperature and humidity)

## Top preview

<img width="1013" height="852" alt="image" src="https://github.com/user-attachments/assets/f603e500-7390-4452-b988-957e856c42a0" />

## Preview 3d render

<img width="1077" height="843" alt="image" src="https://github.com/user-attachments/assets/8e58046c-3156-4138-aa38-8d9374ac05a4" />
<img width="746" height="661" alt="image" src="https://github.com/user-attachments/assets/59d72599-a54d-4d5d-b0b6-0f84c2d720d1" />

## Pin definitions

```c
#define I2C_SDA_PIN 39
#define I2C_SCL_PIN 38

#define CAN_TX_PIN 5
#define CAN_RX_PIN 6

#define SD_DAT0_PIN 47
#define SD_DAT1_PIN 48
#define SD_DAT2_PIN 36
#define SD_DAT3_PIN 35
#define SD_CLK_PIN 33
#define SD_CMD_PIN 34

#define PM_RX_PIN 8
#define PM_TX_PIN 7
#define PM_CS_PIN 13

#define RGB_PIN 12
#define BTN_PIN 21

#define SPI_MOSI_PIN 17
#define TFT_CS_PIN 13
#define TFT_DC_PIN 14
#define TFT_RESET_PIN 18
```
