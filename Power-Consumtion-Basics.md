### Power
In our case we typically have constant voltage sources that mostly deliver a constant potential difference. The power consumption of the device is its voltage multiplied by how much current it draws.

### Static Power
Power drawn by transistors no matter what due to leakage current (power flowing through insulated material) and standby current (unintentional current between Vcc and ground). This draw can be minimized by design and during operation it just kinda happens unless if you just unplug the device.

### Dynamic Power
Power drawn by transistors due to them having capacitance and charging and discharging power during logic level changes. This is the majority of the power draw and is related to the frequency of the device (higher frequency quicker switches, more power draw in IC)
