# Frequently Asked Questions (FAQ)

## 1. What is the price for BeagleCore™?
Initially the unit price will be 55 USD for the BeagleCore™ BCM1 module and 129 USD for the BCS1 Starter-Kit.

## 2. Where can I get the BeagleCore™ and when?
The BeagleCore™ module and Starter-Kit will be sold through [Conrad Electronic](http://www.conrad.com) from April 2016 on.

## 3. Will BeagleCore™ be open source hardware?
Yes. We strongly believe in the power of open source and we heavily rely on open source solutions when it comes to software. So we decided to pay back to the community.

## 4. Will the BCS1 for BeagleCore™ be Open-Source?
Yes. Same as with the BeagleCore™ BCM1.

## 5. What kind of connectors are used to connect the core to the baseboard?
The BeagleCore™ will be soldered right on your custom baseboard. This will make the connection very reliable and cost effective. It also means that the soldering has to be executed by a professional EMS company or by an experienced soldering technician. This package is called Land Grid Array (LGA) package, such as [shown here](http://beaglecore.com/img/soldering.jpg).

## 6. Does the BeagleCore™ module bring out any GPIO pins from the Am3359 that are not available on the BeagleBone Black?
Not really. Maybe 4 to 6 additional GPIOs will be availabe on our BeagleCore, mainly used to emulate all original features of BeagleBone Black.

## 7. What do you mean by „industry standard“?
For genuine embedded industrial applications the existing BeagleBoard hardware is not suitable due to several reasons. Currently professional embedded computer-on-module applications use 100% defined and well engineered standards from PICMG (such as COM Express) or SGET (such as Qseven and SMARC). All of this makes the BeagleCore™ an industrial SOM – a system on module approach for the popular BeagleBone Black.

## 8. What temperature range do BCM1 and BCS1 support?
**BCM1:** The operating temperature range for the module with standard components is 0…60°C (commercial) but optionally you can get an extended temperature range -40…85°C (industrial).
**BCS1:** The starter-kit supports an operating temperature range of 0…60°C (commercial).

## 9. What humidity does BeagleCore support?
Operating: 10 to 90% r. H. non cond.
Storage: 5 to 95% r. H. non cond.

## 10. What about shipment to USA?
Shipment of BeagleCore™ BCM1 and BCS1 to the United States of Ameria (USA) can be made solely through [Rapid Electronics](http://www.rapidonline.com/beaglecore) as part of the Conrad Group.

## 11. What is the power supply needed for BeagleCore™ BCM1?
The voltage supply for BeagleCore™ BCM1 is 5V DC +/- 5%.

## 12. How long are you planning to support the BeagleCore™?
We aim at long-term availability and rely on the information we get from the manufacturers of key-components (i.e. the processor) which indicate a lifetime of 7+ years at present.

## 13. Is it possible to use Gigabit Ethernet with the BeagleCore?
Yes. If you want to get Gigabit Ethernet working on port 1 all signals to support RGMII [are available](http://processors.wiki.ti.com/images/1/12/SK_V1_2A_System_View.jpg). If you choose a proper PHY you should be able to get 10/1000/1000 Mbit working though there might be some limitations to the real speed due to software-limitations and processor speed.