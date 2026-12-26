# Meridian Avionics Hardware
[![View in KiCanvas](https://img.shields.io/badge/View%20in-KiCanvas-7C3AED?style=for-the-badge&logo=kicad&logoColor=white)](https://kicanvas.org/?repo=https%3A%2F%2Fgithub.com%2FSTARI-StA%2Fmeridian-avionics-hardware%2Ftree%2Fmain)
[![Sponsored by pcb.co.uk](https://img.shields.io/badge/Sponsored%20by-pcb.co.uk-0F766E?style=for-the-badge)](https://pcb.co.uk)

This repository hosts the Kicad project for the hardware of the Meridian I avionics system. This is a two-layer PCB designed in-house by STARI and fabricated by the Cleveland Technologies group.


## Key Specs :rocket:
<table align="center">
  <thead>
    <tr>
      <th>Subsystem</th>
      <th>Component</th>
      <th>Role</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td align="center"><b>🧠 Command</b></td>
      <td><code>Pi Zero 2W</code></td>
      <td>Controller</td>
    </tr>
    <tr>
      <td rowspan="2" align="center"><b>📡 Ground Comms</b></td>
      <td><code>Lambda68</code></td>
      <td>868 MHz transceiver</td>
    </tr>
    <tr>
      <td><code>Ceramic Chip Antenna</code></td>
      <td>868 MHz antenna</td>
    </tr>
    <tr>
      <td rowspan="3" align="center"><b>📊 Measurement</b></td>
      <td><code>BMP388</code></td>
      <td>Barometer</td>
    </tr>
    <tr>
      <td><code>Adafruit LSM6DSO32</code></td>
      <td>IMU</td>
    </tr>
    <tr>
      <td><code>Adafruit Ultimate GPS</code></td>
      <td>GPS</td>
    </tr>
    <tr>
      <td align="center"><b>🔋 Power</b></td>
      <td><code>Adafruit PowerBoost 1000 Basic</code></td>
      <td>5 V boost converter</td>
    </tr>
  </tbody>
</table>
  
