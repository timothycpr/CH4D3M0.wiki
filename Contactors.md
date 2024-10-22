The prototype implementation utilized GIGAVAC GX14BA contactors, which need ~3.9A of current (45-50W) to properly trigger the coils. Within 75ms, the primary coil disconnects, leaving only a 2.8W holding coil active. This large current demand drove the choice of the automotive relay and 50W isolated power supply.

45W for 75ms equates to about 3.5 Joules of energy, which is around 50,000uF at 12V DC. However the coils also require at least 8V, so the necessary capacitance is about 62,000uF (68,000uF as the next closest standard coefficient). With two contactors in use, this would need to be doubled to drive the actuation fully from stored charge. Doing so, however, would allow for the use of a much smaller onboard power supply like a 9W TMR 9-1212 or TMR 12-1212.

With 9 watts of DC available from a TMR 9-1212 and 5.6W required to hold the coils, we have about 3.5W available to recharge the caps after they have discharged, or about 300mA (150mA each). This requires ~82 Ohms of current limiting with a 2W power rating. Additionally, these resistors will need to be switched out of the circuit at or above 8V, so as to not impede the discharge capability.

The Arduino Due runs input power through a SS1P3L diode, which is rated for 1.5A at 135C or below. When accounting for efficiencies, this supply would pull around 1A during cap charging and drop to about 600mA while only holding the coils.

The automotive relay can be replaced with something like a G5Q-1A4-DC12, which needs less than 20mA to trigger. The 8A discharge warrants examination of the trace cross section, but the fact that it will be infrequent and last for no more than 75ms means we need only ensure that brief peak can be handled without damage rather than planning for a sustained 8A draw.

A PCB reflecting these changes is forthcoming