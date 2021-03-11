### Some ideas and considerations that came up after the design was done
- Fuse should be placed before ESD protection. There's very little chance (by the nature of it) for the ESD protection to fail short but it's a design flaw nonetheless. IV-12 version has this change already implemented.
- Large value tantalum / electrolytic capacitor would be a good addition for the boost converter to cover the peak current spikes caused by the PWM and help with transcient response. Replacing 3x 10uF with 2x 22uF capacitor is also a good option.
