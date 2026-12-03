# Rainbow for the NES

Here you'll find the Rainbow mapper documentation for the NES and 6502 library for cc65 and asm6.

| File / Folder                                                  | Description                                 |
| -------------------------------------------------------------- | ------------------------------------------- |
| [mapper-doc.md](mapper-doc.md)                                 | Rainbow mapper documentation                |
| [mapper-registers.s](mapper-registers.s)                       | Rainbow mapper registers                    |
| [bootrom.md](bootrom.md)                                       | Rainbow BootROM documentation               |
| [rainbow-patch-format.md](rainbow-patch-format.md)             | Rainbow patch file format                   |
| [rainbow-file-system-format.md](rainbow-file-system-format.md) | Rainbow file system image format            |
| [prg-rom-self-flashing.md](prg-rom-self-flashing.md)           | Rainbow PRG-ROM self-flashing documentation |
| [chr-rom-self-flashing.md](chr-rom-self-flashing.md)           | Rainbow CHR-ROM self-flashing documentation |
| [rainbow-net.md](../rainbow-net.md)                            | Rainbow Net Wi-Fi protocol documentation    |
| [rainbow-net-code-example.md](rainbow-net-code-example.md)     | Rainbow Net example code                    |
| [asm6](asm6)                                                   | ASM6 Rainbow Net library                    |
| [cc65](cc65)                                                   | cc65 Rainbow Net library                    |

# Try it yourself

If you want to try this mapper, here are some resources:

- a custom version of [MesenCE](https://brokestudio.fr/rainbow/emulators) supporting the Rainbow mapper
- ~~a custom version of [FCEUX](https://brokestudio.fr/rainbow/emulators) supporting the Rainbow mapper~~ (see note below)
- a mapper implementation for the [Everdrive N8 and N8 PRO](https://brokestudio.fr/rainbow/everdrive)
- a bunch of [test roms](https://brokestudio.fr/rainbow/test-roms)
- a [rainbow NES boiler plate](https://github.com/BrokeStudio/rainbow-nes-boiler-plate) (using cc65 suite)
- the above documentation
- there's also a [chat demo](https://github.com/BrokeStudio/rainbow-chat) available
- [Rainbow Tool Box](https://github.com/BrokeStudio/RainbowToolBox) for creating file system images and Rainbow patch files

# Notes

- [official MesenCE](https://github.com/nesdev-org/MesenCE) already supports the Rainbow mapper, minus the Wi-Fi feature
- [custom MesenCE](https://github.com/BrokeStudio/MesenCE/) supports the Rainbow mapper, including the Wi-Fi feature (but doesn't support secure TCP connections)
- [custom FCEUX](https://github.com/BrokeStudio/fceux) version hasn't been updated for a long time and is not up to date with the latest mapper features

# Contact

Feel free to give your feedback, and don't hesitate to create your own ROM and server too!  
I'd be happy to test it on real hardware if you want.

You can email me at contact@brokestudio.fr or via the contact form at https://www.brokestudio.fr/contact/

Also, you can join Broke Studio's Discord server https://discord.gg/ccDS9Au, and discuss about the Rainbow project and/or other things :)

> &nbsp;  
> _Antoine GOHIN / Broke Studio_  
> **mail**: contact@brokestudio.fr  
> **web**: https://www.brokestudio.fr  
> **twitter**: @Broke_Studio  
> **facebook**: Broke Studio  
> **instagram**: @broke_studio  
> &nbsp;
