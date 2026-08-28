# Voodoo Rush 4440

The Voodoo Rush 4440 is a custom 12 MB, dual-TMU implementation of the 3dfx
Voodoo Rush architecture. It combines an Alliance ProMotion AT25 or AT3D 2D
controller, a 3dfx FBIjr, and two 3dfx Texture Mapping Units on a single PCI
card. The AT25 and AT3D parts are drop-in replacements for each other.

Retail Voodoo Rush cards were single-TMU designs. The VR4440 implements
a two-TMU configuration: TMU1 feeds TMU0, and TMU0 feeds the FBIjr, similar 
to a Voodoo2.
Each TMU has its own 4 MB texture-memory bank.

![Voodoo Rush 4440 front](6.PHOTOS/S1.jpg)

## Hardware specifications

| Feature | Specification |
| --- | --- |
| Architecture | 3dfx Voodoo Rush / SST-96 |
| 2D controller | Alliance ProMotion AT25 or AT3D |
| 3D framebuffer interface | 3dfx FBIjr `500-0005-04` |
| Texture units | 2x 3dfx TMU `500-0004-02` |
| Total memory | 12 MB |
| Framebuffer memory | 4 MB shared by the AT25/AT3D and FBIjr |
| Texture memory | 4 MB per TMU, 8 MB total |
| Memory devices | 24x `256Kx16` EDO DRAM |
| Host interface | 32-bit 5 V PCI |
| Video output | VGA |
| Standard 3D clock | 50 MHz |
| PCB | Eight layers, approximately 268 x 99 mm |

![Voodoo Rush 4440 back](6.PHOTOS/S4.jpg)

## Glide driver

Dual-TMU operation requires the modified Glide 2.x driver from
[sdz-mods/glide_VR4440](https://github.com/sdz-mods/glide_VR4440).
Its `GLIDE2X.DLL` enables both TMUs and 4 MB of texture memory per TMU. The
regular Voodoo Rush Windows driver is still used for the AT25/AT3D, 2D support,
and the other system components.

Glide 3.x dual-TMU operation is not currently supported. Glide 3.x software can
use the card in single-TMU mode.

## Performance

The second TMU provides a substantial improvement in multitextured software.
The following Quake II results were measured at 640x480 on the same Pentium II
400 MHz system:

| Configuration | 3D clock | Quake II |
| --- | ---: | ---: |
| One TMU, 4 MB texture memory | 50 MHz | 17.6 FPS |
| Two TMUs, 4 MB per TMU | 50 MHz | 27.2 FPS |
| Two TMUs, 4 MB per TMU | 58 MHz | 31.3 FPS |

At the standard 50 MHz clock, enabling the second TMU improves this benchmark
by approximately 55%. Running the dual-TMU card at 58 MHz raises the measured
result to 31.3 FPS.

## Repository structure

| Directory | Contents |
| --- | --- |
| `1.SCH&PCB` | Autodesk EAGLE schematic and PCB source files |
| `2.SCH_PDF` | Schematic exported as PDF |
| `3.P&P` | Top and bottom pick-and-place data |
| `4.BOM` | Bill of materials |
| `5.GERBER` | Copper layers, solder masks, legends, profile, and drill data |
| `6.PHOTOS` | Photos |

## Additional information

More background and development information is available at
[Voodoo Rush 4440 - Rush information](https://sdz-mods.com/index.php/2025/09/27/voodoo-rush-4440-rush-information/).
