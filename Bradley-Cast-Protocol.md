# IMPORTANT

This is a *proposed* protocol, and is currently UNIMPLEMENTED. See the README for details on ASCII encoded protocol currently implemented. Note the radio being used currently does NOT support raw, binary data transmission. 

# Overview

This section of the WiKi is our temporary home for our protocol documentation until our protocol outgrows it, or we find something better-suited. For an overview on the Bradley-Cast protocol, see the "Weather Station Protocol" WiKi page, which talks about design decisions for the protocol. 

# Message Specification

All messages shall be sent in the following format, and shall be in network byte order:

<table>
  <tr>
    <td>STATION ID (64-bit)</td>
    <td>MSG ID (16-bit)</td>
    <td>MSG (Variable-length)</td>
  </tr>
</table>

### STATION ID SPECIFICATION:

A STATION ID will be a unique identifier assigned to each unique device communicating with the broker. The STATION ID will have the following requirements:

- exactly 64 bits long
- MSB format on message transmission

### MESSAGE ID SPECIFICATION:

Each message shall have a message ID attached to it, identifying the type of data contained in the message. The message ID shall:

- Be exactly 2 bytes
- Be populated after the UUID of the device sends the message

# MESSAGES

Technical descriptions of each message capable of being sent over the Bradley-Cast protocol. 

## **ENV DATA MESSAGE**

<table>
   <tr>
     <td>ID:</td>
     <td>0x0010</td>
   </tr>
</table>

**FORMAT:**

<table>
   <tr>
     <td>Temperature (16 bits)</td>
     <td>Humidity (16 bits)</td>
     <td>Pressure (16 bits)</td>
     <td>RSCG (8 bits)</td>
   </tr>
</table>

**WHERE:**

<table>
  <tr>
    <th>NAME</th>
    <th>UNITS</th>
    <th>SCALE</th>
    <th>SIGNED?</th>
    <th>LEN (BYTES)</th>
  </tr>

  <tr>
    <td>Temperature</td>
    <td>Degrees C</td>
    <td>$10^2$</td>
    <td>YES</td>
    <td>2</td>
  </tr>
  <tr>
    <td>Humidity</td>
    <td>Percent</td>
    <td>$10^2$</td>
    <td>NO</td>
    <td>2</td>
  </tr>
  <tr>
    <td>Pressure</td>
    <td>kPa</td>
    <td>$10^2$</td>
    <td>NO</td>
    <td>2</td>
  </tr>
  <tr>
    <td>RSCG</td>
    <td>ENUM / BOOL</td>
    <td>1</td>
    <td>NO</td>
    <td>1</td>
  </tr>
</table>

**RSCG - DETAILS**
<table>
  <tr>
    <td colspan="3">RESERVED</td>
    <td colspan="2">Cloudy/Sunny/Gloomy</td>
    <td>IS RAINING?</td>
  </tr>
  <tr>
    <td>0b1111</td>
    <td>...</td>
    <td>0b011</td>
    <td>0b010</td>
    <td>0b001</td>
    <td>0b000</td>
  </tr>
</table>

**VALID VALUES OF CLOUDY/SUNNY/GLOOMY:**

- `Sunny` = 0
- `Cloudy` = 1
- `Gloomy` = 2

Example Payload (in hex): 

<table>
  <tr>
    <td>01</td>
    <td>90</td>
    <td>10</td>
    <td>16</td>
    <td>27</td>
    <td>FD</td>
    <td>03</td>
  </tr>
</table>

`0x03 = 0b00000011` -> Is raining, and is also cloudy

With:
- Temperature = 4 degrees C
- Pressure = 102.37 kPa
- Humidity = 41.18 %
- IS RAINING
- CLOUDY