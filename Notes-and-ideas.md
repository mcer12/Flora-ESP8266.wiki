### Some ideas and considerations that came up after the design was done
- Add inrush current limiting. Most USB ports / hubs should have some protection already implemented in them but it certainly wouldn't hurt... and is not expensive. AP2337 seems like a good solution for IV-6 and IV-22 clocks. IV-12 version has inrush limiting already implemented.
- Add optional pulldown resistors for anodes. Some tubes are faulty so that some of the segments dimly light up that should be off. 100k resistor to the ground mitigates that issue.
- Fuse should be placed before ESD protection. There's very little chance (by the nature of it) for the ESD protection to fail short but it's a design flaw nonetheless. IV-12 version has this change already implemented.
- Large value tantalum / electrolytic capacitor would be a good addition for the boost converter to cover the peak current spikes caused by the PWM and help with transcient response. Replacing 3x 10uF with 2x 22uF capacitor is also a good option.  
EDIT: This is mostly compensated with pwm phase shift
- Even though 150hz refresh rate is more than enough, replacing ESP8266 with ESP32 would allow for even faster refresh rate and higher pwm resolution. Overall using SPI inside ISR function is not a particularly great idea but it works and doesn't suffer from flicker caused by wifi. That said, such refresh rate with pwm dimming is not possible with software Ticker.
- implement soft start to smoothen inrush current.

### IV-6 clock
- I would design it next time as a single-side design so everything would be reflown instead of havin to hand-solder the componetns at the bottom. The pcb would  have to be larger but the design overall will be thinner which will make up for it.