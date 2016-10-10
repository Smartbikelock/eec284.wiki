# Smart Bike Lock

## Motivation

As lots of bikes were stolen, our group aim to design a smart bike lock that helps resolve the problem.

## Basic Functions

### Alert when parts of bike are missing
Most of bikes which were stolen in UC-Davis, were not stolen in whole part but were stolen by individual part.
For example, my bike was stolen, all expect for a front wheel. 
Thieves always just steal one of these four parts: bike body, bike seat and two wheels.

It will be helpful if somewhere can alert when one of these parts is missing.
As the U Lock is unbreakable, we are considering to let U Lock alert when it can't detect the existence of other parts.
One of the possible way to realize this is using RF. By setting RF tags on these four parts, reader on U Lock can detect if these part are existing or missing.

As tags should be small and convenient, we plan to use active reader - passive tags here, so that there's no need of electrical power for tags.

As the distance between reader(U-Lock) and tags(four parts) is approximate 10cm to 50 cm, RFID tags with frequency of 13.56MHZ are considered to be appropriate for our design. 

RF reader(Arduino) will be embedded in U-Lock, tags can be designed as reflective stripes installed on wheels and body.

### Auto-Lock when leaving 
When hurrying to classroom, you may forget to lock your bike. There's high possibility that you will find your bike lost after your class. If the bike can be locked automatically, you can leave without any worry.

When we embed BLE inside the U-Lock, the bluetooth communication between U-Lock and smart phone will be shut down when we are leaving our bikes for a long distance. The lock can be designed to lock automatically when the bluetooth communication is over.

### Record position when parking 
After several classes, some students may confuse, where I parked my bike? A record of parking position will be helpful in this situation.

Once bluetooth communication between the U-Lock and the smartphone is over, the last position of bike will be recorded by using the GPS data in the smartphone.

## Related Works
###Linka Lock http://linkalock.com
Automatically unlock when you are near the bike.
###Bitlock https://bitlock.co
Created a key-less lock by using Bluetooth communication. Pretty like the technique used in ZipCar. More the one people can use their smartphones to unlock the bike.