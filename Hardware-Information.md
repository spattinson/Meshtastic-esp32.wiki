# Supported Hardware
To use Meshtastic you will need two or more ESP32 development boards equipped with LoRa radio. LoRa uses licence free radio spectrum in what is known as ISM bands (Industrial Scientific Medical). To run the accompanying Android app you need an Android phone or tablet that supports Bluetooth Low Energy (BLE). An IOS version of the app is planned to be released too.
### LoRa frequency Bands
There are several LoRa radio frequency bands supported and these vary by region, you will need to check your local country's laws to see what is legal and recommended in your country. Some countries have more than one frequency band available for use. The countries in the table below are what is applicable to those regions, if you live in a region not listed check [TTN Frequency Plans by Country](https://www.thethingsnetwork.org/docs/lorawan/frequencies-by-country.html) 

Meshtastic configuration options name the bands as follows:

Centre Channel Frequency|Meshtastic Config Name|Country
-----|----|----
903.08Mhz|US|USA
433.175Mhz|EU433|Europe
865.2Mhz|EU865|Europe
920Mhz|JP|Japan
470Mhz|CN|China

If you country has more than one band available for use you may wish to check which band to choose. Factors are:
* Max transmit power allowed in each band?
* Transmit duty cycle limits?
* What other devices may be using the bands?
* If you would like to participate in other public projects like TTN (The Things Network) which band is popular for that?

### GPS
A GPS is recommended. If your module does not have a GPS module location information can be obtained from mobile device via Bluetooth. Additionally correct time of day is needed, that info is provided by GPS module by default, but if your board does not have a GPS it can obtain the time from other nodes in the mesh that do have a GPS.
### Screen
A screen is recommended for Bluetooth pairing, status messages, direction finding
### Recomended Boards
* TT-GO T-Beam
