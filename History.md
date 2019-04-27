# History

With almost 12 months having passed from conception to the v1 public release, the hardware has evolved through a fairly standard development process. We love a "making-of", and we're pretty confident that others will appreciate seeing some of the steps that went into making the finished product.

The first bench prototype was simply an aerial spaghetti-mess of jumper leads between the Pi and Arduino. This quickly proved itself far too fragile, so found itself cable-tied to a piece of 3mm MDF:
![image](https://user-images.githubusercontent.com/11004787/56843763-0dd14d00-68e9-11e9-9335-7f96f24e4d89.png)

The shield with the optos was scavenged from another project, hence the three (disused) transistors. The white cable leaving the shield through the P-clamp is the same one returning top left, plugging into the camera's release cable. Bottom centre is the reed switch, which would later be glued inside the Pelican case. Bottom right on the MDF sheet is the RTC module, covered in a protective plastic bag.

The circuit at this stage was hand-drawn, complete with bad handwriting and problems remembering how to draw a TRS socket:
![image](https://user-images.githubusercontent.com/11004787/56843791-5983f680-68e9-11e9-97a2-4cfbb3dd7d5e.png)

From here we evolved to veroboard/stripboard, and it's this version that's currently (as at May 2019) installed in NZ:
![image](https://user-images.githubusercontent.com/11004787/56843836-c9927c80-68e9-11e9-920d-367f94c558c6.png)

The two 3-way headers at the left-hand edge are actually 'utility' power rails of 3.3V and ground, to help testing and debugging. (The logic probe spent some time powered by these as the interop between Arduino and Pi was fine-tuned.)

Extended testing took place, and rather than exercise the camera's shutter unnecessarily, the bench digital counter was employed to register and count the shots:
![image](https://user-images.githubusercontent.com/11004787/56844000-7c63da00-68ec-11e9-92b0-a600c876ca97.png)

This setup confirmed that the timer was firing as expected. It also meant we could leave the setup running overnight or for days, and the expected count on the LEDs confirmed success. 

Note in this image the MDF prototype kinda discarded at the left. And yes, my desk normally looks something like this, with phones, monitors, keyboards, etc strewn everywhere. The keyboard IS a genuine IBM "Cherry" keyboard, still in use today. The black box with the red button is a 10-minute utility LED timer we built in the 90s. It uses a NatSemi 74C92x multiplexed clock and (from memory) a 555 running fast, divided by the clock chip down to be a 1s source. No, there's no micro-controller here.

Having reached this point, PCB art was the next step, and the first official PCB prototype:
![image](https://user-images.githubusercontent.com/11004787/56843848-ea5ad200-68e9-11e9-95e2-5f8e67256547.png)

You'll notice this isn't all that dissimilar to the final product. The only additions are a resistor overlooked earlier, a few test points, plus the extra pads for all the 2.5mm PCB-mounting sockets we could find. 