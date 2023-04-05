Lately we had so many flaps, we are sharing how to detect which ports are down:

1) Syslog alerts will give you all the downs and ups on any Neutrality circuit

![WhatsApp Image 2023-04-05 at 18 23 40](https://user-images.githubusercontent.com/125565166/230173153-ec27908b-3d92-48c7-b660-f2711230fef7.jpg)

2) By leaving the cursor on the peer ip address you can see its location, here there was a flap at 12:45 GMT between Aru-p01 and Fr2-p02
![WhatsApp Image 2023-04-05 at 18 26 16](https://user-images.githubusercontent.com/125565166/230173353-6596db35-ded1-4a26-8e86-64beb60b57b2.jpg)

3) By leaving the cursor on the first interface down it tells you the destination, here at 12:45 GMT connectivity is physically broken between idr-p01 and fr2-p02, that is a backbone interface and is always the first one to go down (before any client ports)
![WhatsApp Image 2023-04-05 at 18 30 34](https://user-images.githubusercontent.com/125565166/230173531-9d9c9e2f-3dd5-4cc5-a906-c059ad5a90e6.jpg)

4) Still at 12:45 all the "administratively down" ports are all the client ports for unprotected services that are running from the broken backbone interface 1/52 we found out earlier
![WhatsApp Image 2023-04-05 at 18 34 34](https://user-images.githubusercontent.com/125565166/230173665-4cf6d9a1-9ff7-4756-b4fe-4411e2c181fd.jpg)

5) A bit later the physical interface 1/52 comes back up in both idr and fr2, followed by the restoration of the logical (bgp) connection
  At that time you can intervene and log with ssh into all the switches that host the "admin down" ports to bring them up
![WhatsApp Image 2023-04-05 at 18 36 29](https://user-images.githubusercontent.com/125565166/230173938-73317faf-4de4-4bf4-850a-8ff9fc2bb307.jpg)

6) By leaving the cursor on the client interface you can see their NSID so it's easier to answer to client email saying "your service NSID001328 is back up since 12:53 GMT"

![WhatsApp Image 2023-04-05 at 18 40 07](https://user-images.githubusercontent.com/125565166/230174191-1cee8280-4a26-4f83-b422-007e605e2aed.jpg)

7) Just a last screenshot of the ports brought up after the flap on backbone, i just needed to ssh into fr2-p02 and ld4-p01
![WhatsApp Image 2023-04-05 at 18 48 23](https://user-images.githubusercontent.com/125565166/230174326-7be3e526-8383-4955-8c73-87e4692cfae5.jpg)
