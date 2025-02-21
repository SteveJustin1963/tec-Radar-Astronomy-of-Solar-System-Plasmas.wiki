# ref

- https://techlib.com/electronics/vlfwhistle.htm
- http://www.vlf.it/fritz/pocketrx.html
- (google) VLF+Receiver+cct


A lot of what's described in the document *Radar Astronomy of Solar System Plasmas.pdf* involves high-power radar transmitters, large antennas, and space probes, but some experiments can be adapted to a DIY amateur level, especially with modern technology. Here are some ideas:

### **1. Moon Radar Reflections**
- The document discusses radar reflections off the Moon to study plasma density. While high-powered transmitters were used, modern Software-Defined Radios (SDRs) and amateur radio equipment can achieve moon bounce (EME, Earth-Moon-Earth) communication. A large enough dish (3m+) or an array of Yagi antennas with a powerful amplifier (100W+) could allow for rudimentary lunar radar experiments.

### **2. Detecting Solar Activity via Radio Waves**
- The document mentions solar radar reflections, but you don't need to transmit to study the Sun. Passive radio astronomy (using a directional antenna at ~20-40 MHz) can detect solar bursts, which amateur radio astronomers already do. A simple SDR like an RTL-SDR or HackRF One can be used with a log-periodic or dipole antenna.

### **3. Monitoring Planetary Ionospheres**
- The document describes radio occultation techniques with spacecraft. While DIY spacecraft are out of reach, amateur radio operators often listen for signals from Mars probes (e.g., NASA's Perseverance). You could monitor how signals from satellites weaken or distort when they pass behind planets or the Moon, hinting at atmospheric properties.

### **4. Measuring Interplanetary Medium via Doppler Shifts**
- The research used precise Doppler shift measurements to study the solar wind and ionized gases. You can do a simpler version by monitoring Doppler shifts in amateur satellites (e.g., listening to the ISS beacon) or pulsar signals using radio telescopes like the Dwingeloo 25m dish (which is accessible to amateurs remotely).

### **5. Detecting the Solar Wind**
- The document suggests the solar wind could create a "shadow" behind the Moon. You could attempt a simpler detection method using Very Low Frequency (VLF) radio waves, as the solar wind affects Earth's ionosphere, altering VLF propagation. A VLF receiver kit (like a SID monitor) can track changes in radio wave behavior linked to solar activity.

### **6. Passive Lunar and Planetary Radar**
- The document describes bouncing signals off planets. While transmitting to planets is unrealistic for amateurs, you could passively listen for echoes from military radar bouncing off Venus or the Moon (some amateurs do this at ~150 MHz).

---
### **Possible DIY Setup**
- **SDR** (Software-Defined Radio): HackRF One, Airspy, or RTL-SDR.
- **Antennas**: Large Yagi for Moon bounce, loop antennas for solar bursts, or dish antennas for radio astronomy.
- **Amplifiers**: High-gain LNA (Low Noise Amplifier) for receiving weak signals.
- **Software**: GNU Radio, WSJT-X (for Moon bounce), and SDR#.
- **VLF Receiver**: DIY kits or building a loop antenna with an amplifier.

---
### **Conclusion**
While full-scale radar studies of the Sun and planets require powerful transmitters, **passive radio astronomy and signal monitoring** can allow for DIY studies of the ionosphere, solar activity, and even interplanetary plasma effects. If you have a specific aspect you'd like to explore, I can help refine the setup!