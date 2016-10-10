# Smart Bike Lock

## Motivation and Objectives

As lots of bikes or bike parts were stolen, many people carry their seats around. There should be a easier solution to this problem. Our group aim to design a smart bike lock that deals with this issue. The smart bike lock detects whether or not the wheels and the seat of a bike is removed. The lock reminds the user to lock it up after the bike is parked. Also it reminds the user where the bike is parked.

## Basic Functions

### Alarm when parts of a bike are missing
Thanks to the invention of U-locks, most of bikes are not stolen as a whole. Usually only parts like wheels and seats are missing, while the main frame of the bike is still locked firmly to a rack. Typically, a bike can be dissembled into four parts: frame, seat and two wheels. It is helpful if an alarm is available to the rider when some of these parts are removed.
Since a U-Lock which locks the frame to a rack is usually hard to break, it can generate an alarm when it can't detect the existence of other three parts.

### Alarm when rider leaves the bike unlocked
When in a hurry, riders may forget to lock their bikes, which leaves thieves good chances. It will be great if the lock can remind its rider in this case.

### Record position when parking 
Almost everyone has a hard time to remember where a car or a bike is parked. A record of parking position will be helpful in this situation.

One of the possible way to realize this is using RF. By setting RF tags on these four parts, reader on U Lock can detect if these part are existing or missing.
As tags should be small and convenient, we plan to use active reader - passive tags here, so that there's no need of electrical power for tags.

As the distance between reader(U-Lock) and tags(four parts) is approximate 10cm to 50 cm, RFID tags with frequency of 13.56MHZ are considered to be appropriate for our design. 

RF reader(Arduino) will be embedded in U-Lock, tags can be designed as reflective stripes installed on wheels and body.

-------------------------

When we embed BLE inside the U-Lock, the bluetooth communication between U-Lock and smart phone will be shut down when we are leaving our bikes for a long distance. The lock can be designed to lock automatically when the bluetooth communication is over.



Once bluetooth communication between the U-Lock and the smartphone is over, the last position of bike will be recorded by using the GPS data in the smartphone.

## Related Works
###Linka Lock http://linkalock.com
Automatically unlock when you are near the bike.
###Bitlock https://bitlock.co
Created a key-less lock by using Bluetooth communication. Pretty like the technique used in ZipCar. More the one people can use their smartphones to unlock the bike.