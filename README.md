# Meridian Avionics Hardware
[![View in KiCanvas](https://img.shields.io/badge/View%20in-KiCanvas-7C3AED?style=for-the-badge&logo=kicad&logoColor=white)](https://kicanvas.org/?repo=https%3A%2F%2Fgithub.com%2FSTARI-StA%2Fmeridian-avionics-hardware%2Ftree%2Fmain)
[![Sponsored by pcb.co.uk](https://img.shields.io/badge/Sponsored%20by-pcb.co.uk-0F766E?style=for-the-badge)](https://pcb.co.uk)

This repository hosts the Kicad project for the hardware of the Meridian I avionics system. This is a two-layer PCB designed in-house by STARI and fabricated by the Cleveland Technologies group.


## Key Specs :rocket:
### Component List

<table align="left">
  <thead>
    <tr>
      <th>Subsystem</th>
      <th>Component</th>
      <th>Role</th>
      <th>Protocol</th>
      <th>Mounting</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td align="center"><b>Command</b></td>
      <td><code>Pi Zero 2W</code></td>
      <td>Controller</td>
      <td align="center">-</td>
      <td align="center">THT</td>
    </tr>
    <tr>
      <td rowspan="2" align="center"><b>Ground Comms</b></td>
      <td><code>Lambda68</code></td>
      <td>868 MHz transceiver</td>
      <td align="center">SPI</td>
      <td align="center">SMT (castellated)</td>
    </tr>
    <tr>
      <td><code>Ceramic Chip Antenna</code></td>
      <td>868 MHz antenna</td>
      <td align="center">-</td>
      <td align="center">SMT</td>
    </tr>
    <tr>
      <td rowspan="3" align="center"><b>Measurement</b></td>
      <td><code>BMP388</code></td>
      <td>Barometer</td>
      <td align="center">I2C</td>
      <td align="center">THT</td>
    </tr>
    <tr>
      <td><code>Adafruit LSM6DSO32</code></td>
      <td>IMU</td>
      <td align="center">I2C</td>
      <td align="center">THT</td>
    </tr>
    <tr>
      <td><code>Adafruit Ultimate GPS</code></td>
      <td>GPS</td>
      <td align="center">UART</td>
      <td align="center">THT</td>
    </tr>
    <tr>
      <td align="center"><b>Power</b></td>
      <td><code>Adafruit PowerBoost 1000 Basic</code></td>
      <td>5 V boost converter</td>
      <td align="center">-</td>
      <td align="center">THT</td>
    </tr>
  </tbody>
</table>

<br clear="left"/>
<br clear="left"/>

### Specifications

## PCB Specifications

<table>
  <thead>
    <tr>
      <th width="390">Parameter</th>
      <th width="390">Value</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><b>Dimensions</b></td>
      <td>229 mm × 52 mm</td>
    </tr>
    <tr>
      <td><b>Layers</b></td>
      <td>2</td>
    </tr>
    <tr>
      <td><b>Material</b></td>
      <td>FR-4</td>
    </tr>
    <tr>
      <td><b>Thickness</b></td>
      <td>1.6 mm</td>
    </tr>
    <tr>
      <td><b>RF Impedance</b></td>
      <td>50 Ω</td>
    </tr>
    <tr>
      <td><b>Battery</b></td>
      <td>Li-Ion (3.7 V)</td>
    </tr>
  </tbody>
</table>

<br clear="left"/>

