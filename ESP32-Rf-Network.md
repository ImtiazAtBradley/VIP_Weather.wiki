# Under Construction 🚧 🏗️ 🚧 

# Range Issues

Since the first prototype release of the weather station on March 1st, 2024, it's been noted by members of the weather station project that the range is near pitiful. A test was performed on 2024-03-04, which found that walking around the fourth floor, the WiFi signal from the ESP32 was recognizable all throughout the fourth floor, showing a low of `~89db` at some points. 

In this wiki, I want to answer, using some RF calculations why this may be the case. 

# Range in Math

There are ways to calculate this kind of thing, making lots of assumptions. You can find more information [here](https://www.electronicdesign.com/technologies/communications/article/21796484/understanding-wireless-range-calculations), written by people far smarter than myself. 

The long story short is this: **How far can the signal, transmitted from the ESP32, reach?**

To get the distance, we need to know a few things:

- `Frequency (MHz` -> What frequency our WiFi network is on
- `Transmit Power (db)` -> This is the amount of power coming out of the antenna on the weather station.
- `Receive Sensitivity (dbm)` -> The minimal amount of power needed to receive from a transmitter
- `Antenna Gain (db)` -> The amount of power an antenna adds through directionality or, how much power an antenna can focus.
- `Fade Margin (db)` -> This is a margin used for incorporating things that will absorb or reflect the transmit power, like walls, moisture, etc. 

In our case, we're working with the following parameters:

- `Frequency = 2400 MHz` -> Another assumption, this could actually change a bit depending on the channel, but the ESP32 seems to dwell on channels that are close to this based off of very limited testing
- `Transmit power = 20db` -> Configured in code, and is the maximum output power of the ESP32
- `Receive Sensitivity = -85dbm` ->  Typical sensitivity of a common 802.11g module, according to google. 
- `Antenna Gain = 1db` -> A typical value for a PCB antenna
- `Fade Margin = 40db` -> A number that's kind of wishy-washy, but on the high end of the what the source I liked above recommended. This is because of all the extra "stuff" in the rf space here at Bradley University, as well as all the walls that the signal will have to go through. 

**The Next Thing** we need to know, is the [Free Space Path Loss](https://en.wikipedia.org/wiki/Free-space_path_loss#Derivation) formula. Specifically, the form of the equation which uses km for distance and GHz for frequency:

$$
\text{FSPL} = 20\log_{10}{d} + 20\log_{10}{f} - 147.55
$$

Where:

- $f$ is frequency, in GHz
- $d$ is distance, in km

Next, we need to know our **Maximum path loss** for the next formula. The maximum path loss is the difference between your effective transmit power, and your effective receive power.

**In other words, how much power can I lose before the signal strength is too low?**

Maximum path loss is roughly this (with some assumptions):

$$
\text{Max path loss} = \text{Tx power} - \text{Rx sensitivity} + \text{Tx gain} - \text{Fade margin}
$$

Re-arranging this formula for distance ($d$) gives us [source](https://www.electronicdesign.com/technologies/communications/article/21796484/understanding-wireless-range-calculations) (Please note that units change from frequency was in GHz and is now in MHz):

$$
d_{km} = 10^{(\text{max path loss} - 32.44 - 20\log_{10}{f_{MHz})/20}}
$$

# Range Solution

The very very very crude estimated range solution is this:

$$
\text{Max Path Loss} = 20 - (-85) + 1 - 40 = 66\text{db}
$$

$$
d_km = 10^{ ( 66 - 32.44 - 20\log_{10}{2400} ) / 20} = 0.19851\text{km} \approx 198\text{m}
$$

Our estimate is approximately: `198 meters` or `roughly 650 feet`. This matches up okay with tests. 

> **Note: This math makes a ton of assumptions and stuff like this isn't easy to calculate, which is probably why the distance isn't entirely correct.**

# Other Factors That Effect Range

Antenna polarization -> Our antenna probably isn't a [isotropic radiator](https://en.wikipedia.org/wiki/Isotropic_radiator) which means that the signal strength is going to change based on the side of the antenna you're facing. 

![image](https://github.com/ImtiazAtBradley/VIP_Weather/assets/159337982/52461bd4-4dad-495c-be16-d335af984c27)
> [source](https://www.google.com/url?sa=i&url=https%3A%2F%2Fblogs.getcertifiedgetahead.com%2Fwireless-antenna%2F&psig=AOvVaw3EV-dKcspVmDc5e7fCfE_I&ust=1709751713230000&source=images&cd=vfe&opi=89978449&ved=0CBMQjRxqFwoTCLCQtc_n3YQDFQAAAAAdAAAAABAI)


More walls -> The **fade margin** accounts poorly for obstacles, this number may be too high, or too low and is causing an inaccurate estimation.

![image](https://github.com/ImtiazAtBradley/VIP_Weather/assets/159337982/90a2901e-44d8-4722-8d36-201768c3fbd3)
> [source](https://www.google.com/url?sa=i&url=https%3A%2F%2Fluvatfirstbyte.wordpress.com%2F2018%2F11%2F20%2Fwifi-that-sees-through-walls%2F&psig=AOvVaw1xMESYP1pUSkyHeK3kCj3w&ust=1709751783820000&source=images&cd=vfe&opi=89978449&ved=0CBMQjRxqFwoTCPDE_PDn3YQDFQAAAAAdAAAAABAJ)

Elevation -> Since most of the power of the antenna is radiated horizontally, lowering your elevation relative to it is going to significantly decrease your signal strength. (Walk a couple steps down the stairs and see how fast you lose signal)



