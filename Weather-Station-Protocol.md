This will focus on transmitting sensor data to the Raspberry Pi when there are multiple microcontrollers with different sensors.



### **DATA**

We have the following data to transmit:
- Temperature -> 16 bit
- Humidity    -> 16 bit
- Pressure    -> 16 bit

These two are a bit more complicated:
- Rain        -> 1 bit
- Sunny/Cloudy/Gloomy -> 2 bit (instead of 1, 2, 3, we can just use 00, 01, 10 for two bit)

We can export Rain and Sunny/Cloudy/Gloomy together as 3 bits and add 5 bits of padding to export in 8 bit which results in total data being:

- Temperature -> 16 bit
- Humidity    -> 16 bit
- Pressure    -> 16 bit
- RSCG        -> 8 bit

From here on out, Rain, Sunny/Cloudy/Gloomy will be referred to as RSCG.

### **TRANSMITTING**

However, exporting in these bits, we need a way to specify decimal points. Here is how we approach that:

Example: The temperature sensor reads 25.62°C, which is 32 bit. We don't want to transmit the decimal point, as that increases the bit count. So, instead, we can do this:
In the microcontroller, multiply the value by 100. 25.62 x 100 = 2562. Then we transmit this to the Raspberry Pi.
The Raspberry Pi picks up 2562, and we tell the Pi to divide the value by 100, turning it back into 25.62°C. 

### **ENVIRONMENTAL MESSAGE**

The environmental message includes all of this:

TEMP (*C, x100)

HUMID (%, x100)

PRES (kPa, x100)

RSCG (Y/N, NA)


However, we are assuming that the Raspberry Pi is receiving data from different microcontrollers. 
Thus, we need a way to identify the microcontrollers so that the Pi can differentiate between them. We do this with an ID.
We add a unique ID in front of the microcontroller and the environmental message.
So, transmission would look like this:

[ID][ENV MSG] instead of just [ENV MSG] to the Raspberry Pi.
Now we can have unique IDs for each microcontroller to send data to the Pi.

**ID Examples**

Temp ID = 0 (integer) 00 (binary)

Humid ID = 1 (integer) 01 (binary)

Pres ID = 2 (integer) 10 (binary)

RSCG ID = 3 (integer) 11 (binary)
