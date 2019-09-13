### Power
In our case we typically have constant voltage sources that mostly deliver a constant potential difference. The power consumption of the device is its voltage multiplied by how much current it draws. Since we have a mostly constant voltage we can re-word that to be Power=V<sup>2</sup>/R. In other words the higher the resistance, the slower the electrons flow through a device and the less power it consumes. Transistors work a little bit differently since by design they ideally never have a current flowing from Vcc to ground. Their power consumption is due to the properties of the materials they are made of and the frequency they are working at. Most actuators work a little bit differently as well because they are usually controlled by turning the voltage on and off at a certain rate called a duty cycle.

### Transistor Power Draw: Static vs Dynamic 
#### Static Power
Power drawn by transistors no matter what due to leakage current (power flowing through insulated material) and standby current (unintentional current between Vcc and ground). This draw can be minimized by design but during operation it just kinda happens unless if you unplug the device.

#### Dynamic Power
Power drawn by transistors due to them having capacitance and charging and discharging power during logic level changes. This is the majority of the power draw and is related to the frequency of the device (higher frequency quicker switches, more power draw in IC).
