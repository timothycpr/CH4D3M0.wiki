Welcome to the CH4D3M0 wiki!

This project was adopted from Sefs of the MyFocusElectric forums. He did not have the bandwidth to manage a repository, so I've taken on the task of documenting his personal prototype implementation. In the process I have created more generalized configurations that can be repurposed for other vehicles with less difficulty.

This wiki will lay out general theory of CHAdeMO operation, the original vehicle circuit configuration/theory, modified vehicle circuits to utilize more easily obtained components, the Arduino code that runs on the vehicle side and related info on CANBus functionality.

Additionally, a 30kW homebrew CHAdeMO charger was created using Ford's on-board charger modules (SOBDM) controlled by Arduinos that mimic the messaging from the vehicle. This will also be documented but is largely specific to older Ford EV/Hybrid battery packs and would require significantly different hardware and CANBus messaging to be applied to other vehicles. One notable exception is the Mitsubishi MiEV, which has a pack voltage compatible with the existing output.

If possible, I will try to document and potentially modify the onboard charger modules in hopes of boosting the output voltages to levels compatible with other EVs. I will also attempt to document the EVCC module used for later model Ford Focus Electrics as part of their CCS fast charging. Topologically it is nearly identical to this CHAdeMO implementation, but uses a SIGNIFICANTLY different communication protocol over 12V Powerline Communication (PLC) in place of CANBus.