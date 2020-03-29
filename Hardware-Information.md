# Supported Hardware
To use Meshtastic you will need two or more ESP32 development boards equipped with LoRa radio. LoRa uses licence free radio spectrum. To run the accompanying Android app you need an Android phone or tablet that supports Bluetooth Low Energy (BLE). An IOS version of the app is planned to be released too.
### LoRa frequency Bands
There are several LoRa radio frequency bands supported and these vary by region, you will need to check your local country's laws to see what is legal and recommended in your country. Some countries have more than one frequency band available for use. The countries in the table below are what is applicable to those regions, if you live in a region not listed check [TTN Frequency Plans by Country](https://www.thethingsnetwork.org/docs/lorawan/frequencies-by-country.html). You will need to buy hardware that supports your band, boards are sold with different radios to support the different bands, though there is some overlap, Check Semtech sx127x datasheet. 

Meshtastic configuration options name the bands as follows:

Centre Channel Frequency|Meshtastic Config Name|Country
-----|----|----
903.08Mhz|US|USA
433.175Mhz|EU433|Europe
865.2Mhz|EU865|Europe
920Mhz|JP|Japan
470Mhz|CN|China

If your country has more than one band available for use you may wish to check which band to choose. Factors are:
* Max transmit power allowed in each band? If one band allows higher transmit power you can achieve longer range.
* Transmit duty cycle limits? Some regions have tight limits on what percentage of time you can transmit.
* What other devices may be using the bands? There could be more interference/congestion.
* If you would like to participate in other public projects like TTN (The Things Network) which band is popular for that? You can use your device for other projects by simply reflashing it.

### GPS
A GPS is recommended. If your module does not have a GPS module location information can be obtained from mobile device via Bluetooth. Additionally correct time of day is needed, that is provided by GPS module by default, but if your board does not have a GPS it can obtain the time from other nodes in the mesh that do have a GPS.
### Screen
A screen is recommended for Bluetooth pairing, status/debug messages, direction finding etc. An OLED I2C SSD1306 0.96" 128x64px is currently supported. Without a screen you will need to connect your module to a USB port on your computers and use a serial terminal emulator set to 115200baud to obtain the pairing code. If you buy a module without a screen you can buy one for only a few $€£. They are available as blue, white and dual blue/yellow, or blue/red the dual color have have a few rows of pixels at the top or bottom depending on which way you mount it, which are yellow/red and the rest of the screen is blue, so it's really two screens joined together. If you buy a screen to add later pay attention to the pin layout and make sure you buy an I2C screen not an SPI one. On TT-GO T-Beam the I2C pins are by default SCL (SCK) is on pin 22 and SDA is PIN 21, 3.3V and GND pins are nearby so with a bit of realigning the PINS the screen pins can fit directly in the pin headers on the TT-GO T-Beam, see pics below:
![Attach A screen](https://github.com/spattinson/Meshtastic-esp32/raw/master/images/ScreenOrientation.png)

Bend pins to align with holes

![Screen pins location](https://github.com/spattinson/Meshtastic-esp32/raw/master/images/ScreenPins.png)

Pin numbering.

Soldering optional. You do not necessarily need to solder the pins if you are not confident with a soldering iron, just bend the pins slightly after fitment so the screen cannot fall off.

### Recomended Boards

Name|TTGO Lora32 V1.0|TTGO Lora32 V2.0|TTGO Lora32 V2.1|TTGO T-BEAM V0.7|TTGO T-BEAM V1.0|Heltec Lora32
----|----|----|----|----|----|----
"platformio ""environment name"" for Meshtastic builds"|ttgo-lora32-v1|ttgo-lora32-v1|ttgo-lora32-v2|tbeam0.7|tbeam|heltec
Lora radio control signals||||||
SCK|5|5|5|5|5|5
MISO|19|19|19|19|19|19
MOSI|27|27|27|27|27|27
SS|18|18|18|18|18|18
RST|14|14|14|23|14|14
DI0|26|26|26|26|26|26
||||||
I2C Adress|0x3c|0x3c|0x3c|0x3c|0x3c|0x3c
SDA|21|21|4|21|21|4
SCL|22|22|15|22|22|15
oled reset||||||16
||||||
"vext_enable (enables power to display and LORA chip| active low)"||||||21
||||||
Battery voltage|||35|||
LED|||25|14||25
Button||||39|38|0
||||||
GPS TX||||15|12|
GPS RX||||12|34|
||||||
M104 S220AXP192 power management chip address|||||0x34|

* TT-GO T-Beam (T22) - This board is recomended since it has Ublox  Neo 6M or M8 GPS, HopeRF Lora module, an AXP192 power management module, and a socket on the rear for an 18650 lithium battery. They are available with and without screens, eg [Aliexpress T-Beam with screen](https://www.aliexpress.com/item/4000119152086.html) or [Aliexpress T-Beam without screen](https://www.aliexpress.com/item/32875743018.html) There are two main versions of this board 0.7 and 1.0 (newer), the default config is for the 1.0 version, the pins are slightly different for 0.7, but the older ones don't seem to be sold any more.
* Heltec WiFi LoRa32 - This board has a screen but no GPS, location info can be provided by the App instead, or you could get a Ublox GPS and attach it yourself. There is a socket/plug for an external battery. There are at least three variants of this board and clones. <Are they all pin compatible? Add a note on which ones are recommended???> [Aliexpress Heltec LoRa 32](https://www.aliexpress.com/item/4000844202406.html) Heltec also make a range of LoRa products called CubeCell and  **These are not supported, they do not contain an ESP32**
* TT-GO/Lily-Go also make an ESP32 board with LoRa, screen, and a socket for a battery but without GPS, not directly supported, but with the pin definitions it has similar functionality to Heltec board.
* Other ESP32 boards could be supported by defining the pins in configuration.h and creating a definition in platformio.ini, in this instance you would need to install VScode and Platformio and build the project yourself instead of using one of the precompiled firmware images. The LoRa radio needs to be supported by [RadioHead Library](https://github.com/meshtastic/RadioHead), most are. Likewise a Ublox compatible GPS module, and a SSD1306 128x64 I2C screen, and a means of attaching and charging a battery, even if its just a powerbank. Building yourself from a generic ESP32 with battery support and adding LoRa, GPS, and Screen will likely be more expensive and troublesome
