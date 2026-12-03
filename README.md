# Rainbow Project

## What is Rainbow?

The **Rainbow** project started in 2018 as an experimental Wi-Fi interface for the **NES**. Since then, it has undergone more than eight years of hardware and software development, including multiple hardware revisions and continuous improvements to its mapper, firmware, networking protocol, development tools, and documentation.

Rainbow later evolved into a complete cartridge platform featuring an embedded Wi-Fi chip (**ESP8266**, called **ESP** in the documentation), allowing the console to connect to the Internet.

As the project evolved, the Wi-Fi communication protocol (the commands documented in [rainbow-net.md](rainbow-net.md)) was separated from the mapper and named **Rainbow Net**, while **Rainbow** remained the name of the mapper.

Rainbow currently targets the NES, with ports to other platforms planned.

## Why Rainbow?

There are two reasons for this name.

The first one is because when I was learning Verilog and was playing with my CPLD dev board, I wired it with a lot of colored floating wires as you can see in this [Tweet](https://twitter.com/Broke_Studio/status/1031836021976170497), and it looked a lot like a rainbow.

Second reason is because Kevin Hanley from KHAN games is working on a game called Unicorn for the NES, which is based on an old BBS game called Legend of the Red Dragon, and therefore needs a connection to the outside world to be played online. This project would be a great opportunity to help him, and as everyone knows, Unicorns love Rainbows :)

## Games using Rainbow

Rainbow is already being used by games with very different technical requirements:

| Game                                                                               | Status         | Rainbow usage                                                                                                            |
| ---------------------------------------------------------------------------------- | -------------- | ------------------------------------------------------------------------------------------------------------------------ |
| [Super Tilt Bro.](https://www.homebrew-factory.com/nes/47-super-tilt-bro-nes.html) | Released       | Uses Rainbow Net primarily for online multiplayer on real NES hardware, with limited use of the mapper's other features. |
| [Tactus](https://zeta0134.itch.io/tactus)                                          | In development | Does not use Wi-Fi, but makes extensive use of the Rainbow mapper's features.                                            |

Other projects using Rainbow are currently in development and will be added here when they are ready to be announced.

## Documentation

This repository contains the Rainbow Net protocol specification and platform-specific Rainbow mapper documentation.

| File                                            | Description                                                     |
| ----------------------------------------------- | --------------------------------------------------------------- |
| [rainbow-net.md](rainbow-net.md)                | Rainbow Net Wi-Fi protocol documentation                        |
| [NES](NES)                                      | Rainbow mapper documentation for the NES                        |
| [Mega Drive / Genesis](MEGADRIVE-GENESIS) (WIP) | Rainbow mapper documentation for the Mega Drive / Genesis (WIP) |

## Tools

- [Rainbow Tool Box](https://github.com/BrokeStudio/RainbowToolBox) — Create and edit Rainbow file system images and generate patch files for the Rainbow BootROM.

## Credits

The Rainbow project is developed by [Antoine Gohin / Broke Studio](https://twitter.com/Broke_Studio).

Special thanks to:

- [Paul](https://twitter.com/InfiniteNesLive) / [InfiniteNesLives](http://www.infiniteneslives.com) for taking time to explain lots of NES-specific hardware details to me
- Christian Gohin, my father, who helped me design the first prototype board and fix hardware issues
- [Sylvain Gadrat](https://sgadrat.itch.io/super-tilt-bro) aka [RogerBidon](https://twitter.com/RogerBidon) for helping me update [FCEUX](http://www.fceux.com) to emulate the Rainbow mapper
- [Margarita Gadrat](http://www.margarita-gadrat.com) for the Rainbow Net logo
- The NES Wi-Fi Club (cheers guys 😊)
- [NESdev](http://www.nesdev.com) community
- [Zeta](https://bsky.app/profile/zeta0134.bsky.social) for helping me test the Rainbow NES mapper features with his great game Tactus and for helping me with some Verilog code
- Ludy, my wife, for the endless support ❤

## Contact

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
