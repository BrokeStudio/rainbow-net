# Rainbow Net documentation

> **Disclaimer**
>
> This document and the project are still WIP and are subject to modifications.  
> &nbsp;

## Credits

The Rainbow Net project is developed by [Antoine Gohin / Broke Studio](https://twitter.com/Broke_Studio).

Special thanks to :

- [Paul](https://twitter.com/InfiniteNesLive) / [InfiniteNesLives](http://www.infiniteneslives.com) for taking time to explain me lots of NES specific hardware stuff
- Christian Gohin, my father, who helped me designing the first prototype board and fixing hardware issues
- [Sylvain Gadrat](https://sgadrat.itch.io/super-tilt-bro) aka [RogerBidon](https://twitter.com/RogerBidon) for helping me update [FCEUX](http://www.fceux.com) to emulate the Rainbow mapper
- [Margarita Gadrat](http://www.margarita-gadrat.com) for the Rainbow Net logo
- The NES Wi-Fi Club (cheers guys 😊)
- [NESdev](http://www.nesdev.com) community
- [Zeta](https://bsky.app/profile/zeta0134.bsky.social) for helping me testing the Rainbow NES mapper features with his great game Tactus and for helping me with some Verilog code
- Ludy, my wife, for the endless support ❤

## Table of content

- [Rainbow Net documentation](#rainbow-net-documentation)
  - [Credits](#credits)
  - [Table of content](#table-of-content)
  - [What is Rainbow Net?](#what-is-rainbow-net)
  - [Why 'Rainbow'?](#why-rainbow)
  - [Message format](#message-format)
  - [Code example](#code-example)
  - [SD Card Partitioning](#sd-card-partitioning)
  - [Commands overview](#commands-overview)
    - [Commands to the ESP](#commands-to-the-esp)
    - [Commands from the ESP](#commands-from-the-esp)
  - [Commands details](#commands-details)
    - [ESP_GET_STATUS](#esp_get_status)
    - [DEBUG_GET_LEVEL](#debug_get_level)
    - [DEBUG_SET_LEVEL](#debug_set_level)
    - [DEBUG_LOG](#debug_log)
    - [BUFFER_CLEAR_RX_TX](#buffer_clear_rx_tx)
    - [BUFFER_DROP_FROM_ESP](#buffer_drop_from_esp)
    - [ESP_GET_FIRMWARE_VERSION](#esp_get_firmware_version)
    - [ESP_FACTORY_RESET](#esp_factory_reset)
    - [ESP_RESTART](#esp_restart)
    - [WIFI_GET_STATUS](#wifi_get_status)
    - [WIFI_GET_SSID](#wifi_get_ssid)
    - [WIFI_GET_IP_ADDRESS](#wifi_get_ip_address)
    - [WIFI_GET_MAC_ADDRESS](#wifi_get_mac_address)
    - [WIFI_GET_CONFIG](#wifi_get_config)
    - [WIFI_SET_CONFIG](#wifi_set_config)
    - [WIFI_CONNECT](#wifi_connect)
    - [PING_START](#ping_start)
    - [PING_GET_RESULT](#ping_get_result)
    - [AP_GET_SSID](#ap_get_ssid)
    - [AP_GET_IP_ADDRESS](#ap_get_ip_address)
    - [RND_GET_BYTE](#rnd_get_byte)
    - [RND_GET_BYTE_RANGE](#rnd_get_byte_range)
    - [RND_GET_WORD](#rnd_get_word)
    - [RND_GET_WORD_RANGE](#rnd_get_word_range)
    - [SERVER_GET_STATUS](#server_get_status)
    - [SERVER_GET_PING](#server_get_ping)
    - [SERVER_PING_START](#server_ping_start)
    - [SERVER_SET_PROTOCOL](#server_set_protocol)
    - [SERVER_GET_SETTINGS](#server_get_settings)
    - [SERVER_SET_SETTINGS](#server_set_settings)
    - [SERVER_GET_SAVED_SETTINGS](#server_get_saved_settings)
    - [SERVER_SET_SAVED_SETTINGS](#server_set_saved_settings)
    - [SERVER_RESTORE_SAVED_SETTINGS](#server_restore_saved_settings)
    - [SERVER_CONNECT](#server_connect)
    - [SERVER_DISCONNECT](#server_disconnect)
    - [SERVER_SEND_MESSAGE](#server_send_message)
    - [UDP_ADDR_POOL_CLEAR](#udp_addr_pool_clear)
    - [UDP_ADDR_POOL_ADD](#udp_addr_pool_add)
    - [UDP_ADDR_POOL_REMOVE](#udp_addr_pool_remove)
    - [UDP_ADDR_POOL_SEND_MESSAGE](#udp_addr_pool_send_message)
    - [NETWORK_SCAN](#network_scan)
    - [NETWORK_GET_SCAN_RESULT](#network_get_scan_result)
    - [NETWORK_GET_SCANNED_DETAILS](#network_get_scanned_details)
    - [NETWORK_GET_REGISTERED](#network_get_registered)
    - [NETWORK_GET_REGISTERED_DETAILS](#network_get_registered_details)
    - [NETWORK_REGISTER](#network_register)
    - [NETWORK_UNREGISTER](#network_unregister)
    - [NETWORK_SET_ACTIVE](#network_set_active)
  - [File commands details](#file-commands-details)
    - [File paths](#file-paths)
    - [File config](#file-config)
    - [FILE_OPEN](#file_open)
    - [FILE_CLOSE](#file_close)
    - [FILE_STATUS](#file_status)
    - [FILE_EXISTS](#file_exists)
    - [FILE_DELETE](#file_delete)
    - [FILE_SET_CUR](#file_set_cur)
    - [FILE_READ](#file_read)
    - [FILE_WRITE](#file_write)
    - [FILE_APPEND](#file_append)
    - [FILE_COUNT](#file_count)
    - [FILE_GET_LIST](#file_get_list)
    - [FILE_GET_FREE_ID](#file_get_free_id)
    - [FILE_GET_FS_INFO](#file_get_fs_info)
    - [FILE_GET_INFO](#file_get_info)
    - [FILE_DOWNLOAD](#file_download)
    - [FILE_FORMAT](#file_format)
  - [BootROM](#bootrom)
  - [TODO](#todo)

---

## What is Rainbow Net?

**Rainbow** is originally a new mapper for the **NES** that allows to connect the console to the Internet.  
It uses a Wi-Fi chip (**ESP8266**, called **ESP** in this doc) embedded on the cart.  
As the project progressed, I separated the Wi-Fi "protocol" (the commands in this doc) now called **Rainbow Net** but kept the name **Rainbow** for the mapper, currently developed for the NES but porting it to other platforms is planned.

## Why 'Rainbow'?

There are two reasons for this name.

The first one is because when I was learning Verilog and was playing with my CPLD dev board, I wired it with a lot of colored floating wires as you can see in this [Tweet](https://twitter.com/Broke_Studio/status/1031836021976170497), and it looked a lot like a rainbow.

Second reason is because Kevin Hanley from KHAN games is working on a game called Unicorn for the NES, which is based on an old BBS game called Legend of the Red Dragon, and therefore needs a connection to the outside world to be played online. This project would be a great oppurtunity to help him, and as everyone knows, Unicorns love Rainbows :)

## Message format

A message is what is send to or received from the ESP and always have the same format, following these rules:

- First byte is the message length (number of bytes following this first byte, minimum is 1, maximum is 255, _can't be 0_). A complete message is therefore limited to 256 bytes.
- Second byte is the command (see [Commands to the ESP](#Commands-to-the-ESP) and [Commands from the ESP](#Commands-from-the-ESP)).
- Following bytes are the parameters/data for the command.

## Code example

Please check console folders for specific example depending on the system.

## SD Card Partitioning

The SD card must use an MBR partition table with a single FAT32 partition. A 32 KB allocation unit size is recommended.  
Cards previously used as bootable media may use GPT or contain additional partitions. Formatting them through Windows Explorer is not sufficient, as it does not recreate the partition table.  
To restore the card with Rufus:

- Boot selection: Non bootable
- Partition scheme: MBR
- File system: FAT32 or Large FAT32
- Cluster size: 32 KB

**Warning:** This operation erases all data and partitions on the card.

## Commands overview

### Commands to the ESP

| ID        | Command                                                           | Description                                                                           |
| --------- | ----------------------------------------------------------------- | ------------------------------------------------------------------------------------- |
|           |                                                                   | **ESP CMDS**                                                                          |
| 0 / 0x00  | [ESP_GET_STATUS](#ESP_GET_STATUS)                                 | Get ESP status                                                                        |
| 1 / 0x01  | [DEBUG_GET_LEVEL](#DEBUG_GET_LEVEL)                               | Get debug level                                                                       |
| 2 / 0x02  | [DEBUG_SET_LEVEL](#DEBUG_SET_LEVEL)                               | Set debug level                                                                       |
| 3 / 0x03  | [DEBUG_LOG](#DEBUG_LOG)                                           | Debug / Log data                                                                      |
| 4 / 0x04  | [BUFFER_CLEAR_RX_TX](#BUFFER_CLEAR_RX_TX)                         | Clear RX/TX buffers                                                                   |
| 5 / 0x05  | [BUFFER_DROP_FROM_ESP](#BUFFER_DROP_FROM_ESP)                     | Drop messages from TX (ESP->console) buffer                                           |
| 6 / 0x06  | [ESP_GET_FIRMWARE_VERSION](#ESP_GET_FIRMWARE_VERSION)             | Get Rainbow firmware version                                                          |
| 7 / 0x07  | [ESP_FACTORY_RESET](#ESP_FACTORY_RESET)                           | Reset ESP to factory settings                                                         |
| 8 / 0x08  | [ESP_RESTART](#ESP_RESTART)                                       | Restart the ESP                                                                       |
|           |                                                                   | **WIFI CMDS**                                                                         |
| 9 / 0x09  | [WIFI_GET_STATUS](#WIFI_GET_STATUS)                               | Get Wi-Fi connection status                                                           |
| 10 / 0x0A | [WIFI_GET_SSID](#WIFI_GET_SSID)                                   | Get Wi-Fi network SSID                                                                |
| 11 / 0x0B | [WIFI_GET_IP_ADDRESS](#WIFI_GET_IP_ADDRESS)                       | Get Wi-Fi IP address                                                                  |
| 59 / 0x3B | [WIFI_GET_MAC_ADDRESS](#WIFI_GET_MAC_ADDRESS)                     | Get Wi-Fi mac address                                                                 |
| 12 / 0x0C | [WIFI_GET_CONFIG](#WIFI_GET_CONFIG)                               | Get Wi-Fi / access point / web server config                                          |
| 13 / 0x0D | [WIFI_SET_CONFIG](#WIFI_SET_CONFIG)                               | Set Wi-Fi / access point / web server config                                          |
| 60 / 0x3C | [WIFI_CONNECT](#WIFI_CONNECT)                                     | Connect to Wi-Fi if possible                                                          |
|           |                                                                   | **PING CMDS**                                                                         |
| 61 / 0x3D | [PING_START](#PING_START)                                         | Start pinging passed hostname                                                         |
| 62 / 0x3E | [PING_GET_RESULT](#PING_GET_RESULT)                               | Get ping results                                                                      |
|           |                                                                   | **ACCESS POINT CMDS**                                                                 |
| 14 / 0x0E | [AP_GET_SSID](#AP_GET_SSID)                                       | Get access point network SSID                                                         |
| 15 / 0x0F | [AP_GET_IP_ADDRESS](#AP_GET_IP_ADDRESS)                           | Get access point IP address                                                           |
|           |                                                                   | **RND CMDS**                                                                          |
| 16 / 0x10 | [RND_GET_BYTE](#RND_GET_BYTE)                                     | Get random byte                                                                       |
| 17 / 0x11 | [RND_GET_BYTE_RANGE](#RND_GET_BYTE_RANGE)                         | Get random byte between custom min/max                                                |
| 18 / 0x12 | [RND_GET_WORD](#RND_GET_WORD)                                     | Get random word                                                                       |
| 19 / 0x13 | [RND_GET_WORD_RANGE](#RND_GET_WORD_RANGE)                         | Get random word between custom min/max                                                |
|           |                                                                   | **SERVER CMDS**                                                                       |
| 20 / 0x14 | [SERVER_GET_STATUS](#SERVER_GET_STATUS)                           | Get server connection status                                                          |
| 21 / 0x15 | [SERVER_GET_PING](#SERVER_GET_PING)                               | Get ping between ESP and server                                                       |
| 63 / 0x3F | [SERVER_PING_START](#SERVER_PING_START)                           | Start pinging configured server hostname                                              |
| 22 / 0x16 | [SERVER_SET_PROTOCOL](#SERVER_SET_PROTOCOL)                       | Set protocol to be used to communicate (TCP/UDP)                                      |
| 23 / 0x17 | [SERVER_GET_SETTINGS](#SERVER_GET_SETTINGS)                       | Get current server host name and port                                                 |
| 24 / 0x18 | [SERVER_SET_SETTINGS](#SERVER_SET_SETTINGS)                       | Set current server host name and port                                                 |
| 25 / 0x19 | [SERVER_GET_SAVED_SETTINGS](#SERVER_GET_SAVED_SETTINGS)           | Get server host name and port values saved in the Rainbow Net configuration file      |
| 26 / 0x1A | [SERVER_SET_SAVED_SETTINGS](#SERVER_SET_SAVED_SETTINGS)           | Set server host name and port values saved in the Rainbow Net configuration file      |
| 27 / 0x1B | [SERVER_RESTORE_SAVED_SETTINGS](#SERVER_RESTORE_SAVED_SETTINGS)   | Restore server host name and port to saved values from Rainbow Net configuration file |
| 28 / 0x1C | [SERVER_CONNECT](#SERVER_CONNECT)                                 | Connect to server                                                                     |
| 29 / 0x1D | [SERVER_DISCONNECT](#SERVER_DISCONNECT)                           | Disconnect from server                                                                |
| 30 / 0x1E | [SERVER_SEND_MESSAGE](#SERVER_SEND_MESSAGE)                       | Send message to server                                                                |
|           |                                                                   | **UDP ADDRESS POOL CMDS**                                                             |
| 55 / 0x37 | [UDP_ADDR_POOL_CLEAR](#UDP_ADDR_POOL_CLEAR)                       | Clear the UDP address pool                                                            |
| 56 / 0x38 | [UDP_ADDR_POOL_ADD](#UDP_ADDR_POOL_ADD)                           | Add an IP address to the UDP address pool                                             |
| 57 / 0x39 | [UDP_ADDR_POOL_REMOVE](#UDP_ADDR_POOL_REMOVE)                     | Remove an IP address from the UDP address pool                                        |
| 58 / 0x3A | [UDP_ADDR_POOL_SEND_MESSAGE](#UDP_ADDR_POOL_SEND_MESSAGE)         | Send a message to all the addresses in the UDP address pool                           |
|           |                                                                   | **NETWORK CMDS**                                                                      |
| 31 / 0x1F | [NETWORK_SCAN](#NETWORK_SCAN)                                     | Scan networks synchronously or asynchronously                                         |
| 32 / 0x20 | [NETWORK_GET_SCAN_RESULT](#NETWORK_GET_SCAN_RESULT)               | Get result of the last scan                                                           |
| 33 / 0x21 | [NETWORK_GET_DETAILS](#NETWORK_GET_DETAILS)                       | Get network SSID                                                                      |
| 34 / 0x22 | [NETWORK_GET_REGISTERED](#NETWORK_GET_REGISTERED)                 | Get registered networks status                                                        |
| 35 / 0x23 | [NETWORK_GET_REGISTERED_DETAILS](#NETWORK_GET_REGISTERED_DETAILS) | Get registered network SSID                                                           |
| 36 / 0x24 | [NETWORK_REGISTER](#NETWORK_REGISTER)                             | Register network                                                                      |
| 37 / 0x25 | [NETWORK_UNREGISTER](#NETWORK_UNREGISTER)                         | Unregister network                                                                    |
| 38 / 0x26 | [NETWORK_SET_ACTIVE](#NETWORK_SET_ACTIVE)                         | Set active network                                                                    |
|           |                                                                   | **FILE CMDS**                                                                         |
| 39 / 0x27 | [FILE_OPEN](#FILE_OPEN)                                           | Open working file                                                                     |
| 40 / 0x28 | [FILE_CLOSE](#FILE_CLOSE)                                         | Close working file                                                                    |
| 41 / 0x29 | [FILE_STATUS](#FILE_STATUS)                                       | Get working file status                                                               |
| 42 / 0x2A | [FILE_EXISTS](#FILE_EXISTS)                                       | Check if file exists                                                                  |
| 43 / 0x2B | [FILE_DELETE](#FILE_DELETE)                                       | Delete a file                                                                         |
| 44 / 0x2C | [FILE_SET_CUR](#FILE_SET_CUR)                                     | Set working file cursor position a file                                               |
| 45 / 0x2D | [FILE_READ](#FILE_READ)                                           | Read working file (at specific position)                                              |
| 46 / 0x2E | [FILE_WRITE](#FILE_WRITE)                                         | Write working file (at specific position)                                             |
| 47 / 0x2F | [FILE_APPEND](#FILE_APPEND)                                       | Append data to working file                                                           |
| 48 / 0x30 | [FILE_COUNT](#FILE_COUNT)                                         | Get number of tiles in a specific path                                                |
| 49 / 0x31 | [FILE_GET_LIST](#FILE_GET_LIST)                                   | Get list of existing files in a specific path (automatic mode only)                   |
| 50 / 0x32 | [FILE_GET_FREE_ID](#FILE_GET_FREE_ID)                             | Get an unexisting file ID in a specific path (automatic mode only)                    |
| 51 / 0x33 | [FILE_GET_FS_INFO](#FILE_GET_FS_INFO)                             | Get file system details (ESP flash or SD card)                                        |
| 52 / 0x34 | [FILE_GET_INFO](#FILE_GET_INFO)                                   | Get file info (size + crc32)                                                          |
| 53 / 0x35 | [FILE_DOWNLOAD](#FILE_DOWNLOAD)                                   | Download a file from a giving URL to a specific path index / file index               |
| 54 / 0x36 | [FILE_FORMAT](#FILE_FORMAT)                                       | Format file system                                                                    |

### Commands from the ESP

| ID        | Command                                                                       | Description                                             |
| --------- | ----------------------------------------------------------------------------- | ------------------------------------------------------- |
|           |                                                                               | **ESP CMDS**                                            |
| 0 / 0x00  | [READY](#ESP_GET_STATUS)                                                      | ESP is ready                                            |
| 1 / 0x01  | [DEBUG_LEVEL](#DEBUG_GET_LEVEL)                                               | Return debug configuration                              |
| 2 / 0x02  | [ESP_FIRMWARE_VERSION](#ESP_GET_FIRMWARE_VERSION)                             | Return ESP/Rainbow firmware version                     |
| 3 / 0x03  | [ESP_FACTORY_RESET](#ESP_FACTORY_RESET)                                       | Return result code (see command for details)            |
|           |                                                                               | **WIFI CMDS**                                           |
| 4 / 0x04  | [WIFI_STATUS](#WIFI_GET_STATUS)                                               | Return Wi-Fi connection status                          |
| 5 / 0x05  | SSID ([WIFI](#WIFI_GET_SSID)/[AP](#AP_GET_SSID))                              | Return Wi-Fi / access point SSID                        |
| 6 / 0x06  | IP_ADDRESS ([WIFI](#WIFI_GET_IP_ADDRESS)/[AP](#AP_GET_IP_ADDRESS))            | Return Wi-Fi / access point IP address                  |
| 28 / 0x1C | [MAC_ADDRESS](#WIFI_GET_MAC_ADDRESS)                                          | Return Wi-Fi mac address                                |
| 7 / 0x07  | [WIFI_CONFIG](#WIFI_GET_CONFIG)                                               | Return Wi-Fi station / access point / web server status |
|           |                                                                               | **PING CMDS**                                           |
| 29 / 0x1D | [PING_STATUS](#PING_START)                                                    | Return ping status                                      |
| 30 / 0x1E | [PING_RESULT](#PING_GET_RESULT)                                               | Return ping result                                      |
|           |                                                                               | **RND CMDS**                                            |
| 8 / 0x08  | [RND_BYTE](#RND_GET_BYTE)                                                     | Return random byte value                                |
| 9 / 0x09  | [RND_WORD](#RND_GET_WORD)                                                     | Return random word value                                |
|           |                                                                               | **SERVER CMDS**                                         |
| 10 / 0x0A | [SERVER_STATUS](#SERVER_GET_STATUS)                                           | Return server connection status                         |
| 11 / 0x0B | [SERVER_PING](#SERVER_GET_PING)                                               | Return ping result                                      |
| 12 / 0x0C | [SERVER_SETTINGS](#SERVER_GET_SETTINGS)                                       | Return server settings (host name + port)               |
| 13 / 0x0D | [MESSAGE_FROM_SERVER](#SERVER_GET_NEXT_MESSAGE)                               | Message from server                                     |
|           |                                                                               | **NETWORK CMDS**                                        |
| 14 / 0x0E | NETWORK_SCAN_RESULT ([SYNC](#NETWORK_SCAN)/[ASYNC](#NETWORK_GET_SCAN_RESULT)) | Return result of last scan                              |
| 15 / 0x0F | [NETWORK_GET_SCANNED_DETAILS](#NETWORK_GET_SCANNED_DETAILS)                   | Return details for a scanned network                    |
| 16 / 0x10 | [NETWORK_REGISTERED_DETAILS](#NETWORK_GET_REGISTERED_DETAILS)                 | Return SSID for a registered network                    |
| 17 / 0x11 | [NETWORK_REGISTERED](#NETWORK_GET_REGISTERED)                                 | Return registered networks status                       |
|           |                                                                               | **FILE CMDS**                                           |
| 18 / 0x12 | [FILE_STATUS](#FILE_STATUS)                                                   | Return working file status                              |
| 19 / 0x13 | [FILE_EXISTS](#FILE_EXISTS)                                                   | Return if file exists or not                            |
| 20 / 0x14 | [FILE_DELETE](#FILE_DELETE)                                                   | Return result code (see command for details)            |
| 21 / 0x15 | [FILE_LIST](#FILE_GET_LIST)                                                   | Return path file list                                   |
| 22 / 0x16 | [FILE_DATA](#FILE_READ)                                                       | Return file data                                        |
| 23 / 0x17 | [FILE_COUNT](#FILE_COUNT)                                                     | Return file count in a specific path                    |
| 24 / 0x18 | [FILE_ID](#FILE_GET_FREE_ID)                                                  | Return a free file ID                                   |
| 25 / 0x19 | [FILE_FS_INFO](#FILE_GET_INFO)                                                | Return file system info                                 |
| 26 / 0x1A | [FILE_INFO](#FILE_GET_INFO)                                                   | Return file info (size + CRC32)                         |
| 27 / 0x1B | [FILE_DOWNLOAD](#FILE_DOWNLOAD)                                               | Return result code (see command for details)            |

## Commands details

### ESP_GET_STATUS

This command asks the ESP if it's ready and returns additionnal information.  
The ESP will only answer when ready, so once you sent the message, just wait for the answer.

| Byte | Description                                 | Example          |
| ---- | ------------------------------------------- | ---------------- |
| 0    | Length of the message (excluding this byte) | `1`              |
| 1    | Command ID (see commands to ESP)            | `ESP_GET_STATUS` |

**Returns:**

| Byte | Description                                     | Example     |
| ---- | ----------------------------------------------- | ----------- |
| 0    | Length of the message (excluding this byte)     | `2`         |
| 1    | Command ID (see commands from ESP)              | `READY`     |
| 2    | Access point config                             | `%zzzzzzzs` |
|      | s: SD card is present (0: no / 1: yes)          |             |
|      | z: reserved for future use, must be set to zero |             |

[Back to command list](#Commands-overview)

---

### DEBUG_GET_LEVEL

This command returns the debug level.

| Byte | Description                                 | Example           |
| ---- | ------------------------------------------- | ----------------- |
| 0    | Length of the message (excluding this byte) | `1`               |
| 1    | Command ID (see commands to ESP)            | `DEBUG_GET_LEVEL` |

**Returns:**

| Byte | Description                                 | Example       |
| ---- | ------------------------------------------- | ------------- |
| 0    | Length of the message (excluding this byte) | `2`           |
| 1    | Command ID (see commands from ESP)          | `DEBUG_LEVEL` |
| 2    | Debug configuration value                   | `0`           |

See [DEBUG_SET_LEVEL](#DEBUG_SET_LEVEL) command for debug level value details

[Back to command list](#Commands-overview)

---

### DEBUG_SET_LEVEL

This command sets the debug level.

| Byte | Description                                 | Example           |
| ---- | ------------------------------------------- | ----------------- |
| 0    | Length of the message (excluding this byte) | `2`               |
| 1    | Command ID (see commands to ESP)            | `DEBUG_SET_LEVEL` |
| 2    | Debug level value                           | `1`               |

**The debug level value uses bits like this:**

```
7  bit  0
---- ----
.... .nsd
      |||
      ||+-  enable/disable dev logs
      |+--  enable/disable serial logs
      |     outputs what is sent to the console
      +---  enable/disable network logs
            outputs what is received from the outside world (TCP/UDP)

Note: serial/network logs are not recommended when lots of messages are exchanged (ex: during real-time game)

```

[Back to command list](#Commands-overview)

---

### DEBUG_LOG

This command logs data on the serial port of the ESP.  
Can be read using a UART/USB adapter, RX to pin 5 of the Rainbow board edge connector, GND to pin 6.  
Bit 0 of the debug level needs to be set (see [DEBUG_SET_LEVEL](#DEBUG_SET_LEVEL)).

| Byte | Description                                 | Example     |
| ---- | ------------------------------------------- | ----------- |
| 0    | Length of the message (excluding this byte) | `4`         |
| 1    | Command ID (see commands to ESP)            | `DEBUG_LOG` |
| 2    | Data                                        | `0x2F`      |
| 3    | Data                                        | `0x41`      |
| 4    | Data                                        | `0xAC`      |

[Back to command list](#Commands-overview)

---

### BUFFER_CLEAR_RX_TX

This command clears TX/RX buffers.  
Should be used on startup to make sure that we start with a clean setup.

**Important** do NOT send another message right after sending a BUFFER_CLEAR_RX_TX command. The new message would arrive before the buffers are cleared and would then be lost. However, you can send ESP_GET_STATUS until you get a response, and then read $4100 until $4101.7 is 0.

**Note:** sending a BUFFER_CLEAR_RX_TX at the ROM startup is HIGLY recommended to avoid undefined behaviour if resetting the console in the middle of communication between the console and the ESP.

| Byte | Description                                 | Example              |
| ---- | ------------------------------------------- | -------------------- |
| 0    | Length of the message (excluding this byte) | `1`                  |
| 1    | Command ID (see commands to ESP)            | `BUFFER_CLEAR_RX_TX` |

[Back to command list](#Commands-overview)

---

### BUFFER_DROP_FROM_ESP

This command drops messages of a given type from TX (ESP->console) buffer.  
You can keep the most recent messages using the second parameter.

| Byte | Description                                 | Example                |
| ---- | ------------------------------------------- | ---------------------- |
| 0    | Length of the message (excluding this byte) | `3`                    |
| 1    | Command ID (see commands to ESP)            | `BUFFER_DROP_FROM_ESP` |
| 2    | Message type / ID (see commands to ESP)     | `MESSAGE_FROM_SERVER`  |
| 3    | Number of most recent messages to keep      | `1`                    |

[Back to command list](#Commands-overview)

---

### ESP_GET_FIRMWARE_VERSION

This command returns the Rainbow firmware version.

| Byte | Description                                 | Example                    |
| ---- | ------------------------------------------- | -------------------------- |
| 0    | Length of the message (excluding this byte) | `1`                        |
| 1    | Command ID (see commands to ESP)            | `ESP_GET_FIRMWARE_VERSION` |

**Returns:**

| Byte | Description                                 | Example                |
| ---- | ------------------------------------------- | ---------------------- |
| 0    | Length of the message (excluding this byte) | `22`                   |
| 1    | Command ID (see commands from ESP)          | `ESP_FIRMWARE_VERSION` |
| 2    | Firmware version string length              | `20`                   |
| 3    | Firmware version string                     | `0`                    |
| 4    | ...                                         | `.`                    |
| 5    | ...                                         | `0`                    |
| 6    | ...                                         | `.`                    |
| 7    | ...                                         | `0`                    |
| 8    | ...                                         | `-`                    |
| 9    | ...                                         | `d`                    |
| 10   | ...                                         | `e`                    |
| 11   | ...                                         | `v`                    |
| 12   | ...                                         | `+`                    |
| 13   | ...                                         | `b`                    |
| 14   | ...                                         | `u`                    |
| 15   | ...                                         | `i`                    |
| 16   | ...                                         | `l`                    |
| 17   | ...                                         | `d`                    |
| 18   | ...                                         | `.`                    |
| 19   | ...                                         | `1`                    |
| 20   | ...                                         | `1`                    |
| 21   | ...                                         | `5`                    |
| 22   | ...                                         | `3`                    |

[Back to command list](#Commands-overview)

---

### ESP_FACTORY_RESET

This command resets the ESP to factory settings.  
Web application folder `/web` will be deleted and config file will be reset.  
Other files will be preserved.  
This won't reset the ESP firmware to a previous version.

| Byte | Description                                 | Example             |
| ---- | ------------------------------------------- | ------------------- |
| 0    | Length of the message (excluding this byte) | `1`                 |
| 1    | Command ID (see commands to ESP)            | `ESP_FACTORY_RESET` |

**Returns:**

| Byte | Description                                 | Example                  |
| ---- | ------------------------------------------- | ------------------------ |
| 0    | Length of the message (excluding this byte) | `2`                      |
| 1    | Command ID (see commands from ESP)          | `ESP_FACTORY_RESET`      |
| 2    | Wi-Fi status (see below)                    | `WIFI_STATUS::CONNECTED` |

**Result codes:**

| Value | WIFI_STATUS               | Description                          |
| ----- | ------------------------- | ------------------------------------ |
| 0     | SUCCESS                   | Factory reset successfully completed |
| 1     | ERROR_WHILE_SAVING_CONFIG | Error while saving config file       |
| 2     | ERROR_WHILE_DELETING_TWEB | Error while deleting folder `/tweb`  |
| 3     | ERROR_WHILE_DELETING_WEB  | Error while deleting folder `/web`   |

[Back to command list](#Commands-overview)

---

### ESP_RESTART

This command resets the ESP.

| Byte | Description                                 | Example       |
| ---- | ------------------------------------------- | ------------- |
| 0    | Length of the message (excluding this byte) | `1`           |
| 1    | Command ID (see commands to ESP)            | `ESP_RESTART` |

[Back to command list](#Commands-overview)

---

### WIFI_GET_STATUS

This command asks the Wi-Fi status.

| Byte | Description                                 | Example           |
| ---- | ------------------------------------------- | ----------------- |
| 0    | Length of the message (excluding this byte) | `1`               |
| 1    | Command ID (see commands to ESP)            | `WIFI_GET_STATUS` |

**Returns:**

| Byte | Description                                 | Example                      |
| ---- | ------------------------------------------- | ---------------------------- |
| 0    | Length of the message (excluding this byte) | `4`                          |
| 1    | Command ID (see commands from ESP)          | `WIFI_STATUS`                |
| 2    | Wi-Fi status (see below)                    | `WIFI_STATUS::CONNECTED`     |
| 3    | Wi-Fi error (see below)                     | `WIFI_ERROR::NO_ERROR`       |
| 4    | ESP Wi-Fi status (see below)                | `WIFI_ESP_STATUS::CONNECTED` |
|      | _**If the Wi-Fi status is NOT_CONNECTED,**_ |                              |
|      | _**you can check the Wi-Fi error.**_        |                              |

**Wi-Fi status:**

| Value | WIFI_STATUS   | Description                 |
| ----- | ------------- | --------------------------- |
| 0     | NOT_CONNECTED | Wi-Fi not connected         |
| 1     | CONNECTING    | Connecting to Wi-Fi network |
| 2     | CONNECTED     | Connected to Wi-Fi network  |

**Wi-Fi error:**

We recommend using these Wi-Fi errors instead of the ESP ones.

| Value | WIFI_ERROR        | Description                       |
| ----- | ----------------- | --------------------------------- |
| 255   | UNKNOWN_ERROR     | Unknown error                     |
| 0     | NO_ERROR          | No error                          |
| 1     | NO_SSID_AVAIL     | Configured SSID cannot be reached |
| 2     | CONNECTION_FAILED | Wi-Fi connection failed           |
| 3     | CONNECTION_LOST   | Wi-Fi connection lost             |
| 4     | WRONG_PASSWORD    | Configured password is incorrect  |

**ESP Wi-Fi status:**

| Value | WIFI_STATUS     | Description                                |
| ----- | --------------- | ------------------------------------------ |
| 0     | IDLE_STATUS     | Temporary status assigned between statuses |
| 1     | NO_SSID_AVAIL   | Configured SSID cannot be reached          |
| 2     | SCAN_COMPLETED  | Network scan completed                     |
| 3     | CONNECTED       | Wi-Fi connected                            |
| 4     | CONNECT_FAILED  | Wi-Fi connection failed                    |
| 5     | CONNECTION_LOST | Wi-Fi connection lost                      |
| 6     | WRONG_PASSWORD  | Configured password is incorrect           |
| 7     | DISCONNECTED    | Disconnected from network                  |

[Back to command list](#Commands-overview)

---

### WIFI_GET_SSID

This command returns the Wi-Fi SSID (if Wi-Fi is enabled and connected).

| Byte | Description                                 | Example         |
| ---- | ------------------------------------------- | --------------- |
| 0    | Length of the message (excluding this byte) | `1`             |
| 1    | Command ID (see commands to ESP)            | `WIFI_GET_SSID` |

**Returns:**

| Byte | Description                                                              | Example |
| ---- | ------------------------------------------------------------------------ | ------- |
| 0    | Length of the message (excluding this byte; 1 to 34)                     | `9`     |
| 1    | Command ID (see commands from ESP)                                       | `SSID`  |
|      | _**the next bytes are returned only if Wi-Fi is enabled and connected**_ |         |
| 2    | SSID string length (max 32)                                              | `7`     |
| 3    | SSID string                                                              | `M`     |
| 4    | ...                                                                      | `Y`     |
| 5    | ...                                                                      | `_`     |
| 6    | ...                                                                      | `S`     |
| 7    | ...                                                                      | `S`     |
| 8    | ...                                                                      | `I`     |
| 9    | ...                                                                      | `D`     |

[Back to command list](#Commands-overview)

---

### WIFI_GET_IP_ADDRESS

This command asks for the Wi-Fi IP address (if Wi-Fi is enabled and connected).  
Returned message will use string format if the output format value is not provided or if provided value is different than 0 or 1.

| Byte    | Description                                                              | Example               |
| ------- | ------------------------------------------------------------------------ | --------------------- |
| 0       | Length of the message (excluding this byte)                              | `1` or `2`            |
| 1       | Command ID (see commands to ESP)                                         | `WIFI_GET_IP_ADDRESS` |
|         | _**the next byte is required if you want to specify the output format**_ |                       |
| 2 (opt) | Output format (0: string / 1: bytes)                                     | `0` or `1`            |

**Returns (string mode):**

| Byte | Description                                                              | Example      |
| ---- | ------------------------------------------------------------------------ | ------------ |
| 0    | Length of the message (excluding this byte)                              | `1` or more  |
| 1    | Command ID (see commands from ESP)                                       | `IP_ADDRESS` |
|      | _**the next bytes are returned only if Wi-Fi is enabled and connected**_ |              |
| 2    | IP address string length                                                 | `12`         |
| 3    | IP address string                                                        | `1`          |
| 4    | ...                                                                      | `9`          |
| 5    | ...                                                                      | `2`          |
| 6    | ...                                                                      | `.`          |
| 7    | ...                                                                      | `1`          |
| 8    | ...                                                                      | `6`          |
| 9    | ...                                                                      | `8`          |
| 10   | ...                                                                      | `.`          |
| 11   | ...                                                                      | `1`          |
| 12   | ...                                                                      | `.`          |
| 13   | ...                                                                      | `2`          |
| 14   | ...                                                                      | `0`          |

**Returns (bytes mode):**

| Byte | Description                                                             | Example      |
| ---- | ----------------------------------------------------------------------- | ------------ |
| 0    | Length of the message (excluding this byte)                             | `1` or `5`   |
| 1    | Command ID (see commands from ESP)                                      | `IP_ADDRESS` |
|      | _**the next bytes are returned only if Wi-Fi is active and connected**_ |              |
| 2    | IP address high byte                                                    | `0xC0`       |
| 3    | ...                                                                     | `0xA8`       |
| 4    | ...                                                                     | `0x01`       |
| 5    | IP address low byte                                                     | `0x14`       |

[Back to command list](#Commands-overview)

---

### WIFI_GET_MAC_ADDRESS

This command returns the Wi-Fi mac address.  
Returned message will use string format if the output format value is not provided or if provided value is different than 0 or 1.

| Byte    | Description                                                              | Example                |
| ------- | ------------------------------------------------------------------------ | ---------------------- |
| 0       | Length of the message (excluding this byte)                              | `1` or `2`             |
| 1       | Command ID (see commands to ESP)                                         | `WIFI_GET_MAC_ADDRESS` |
|         | _**the next byte is required if you want to specify the output format**_ |                        |
| 2 (opt) | Output format (0: string / 1: bytes)                                     | `0` or `1`             |

**Returns (string mode):**

| Byte | Description                                 | Example       |
| ---- | ------------------------------------------- | ------------- |
| 0    | Length of the message (excluding this byte) | `19`          |
| 1    | Command ID (see commands from ESP)          | `MAC_ADDRESS` |
| 2    | Mac address string length                   | `17`          |
| 3    | Mac address string                          | `B`           |
| 4    | ...                                         | `C`           |
| 5    | ...                                         | `:`           |
| 6    | ...                                         | `D`           |
| 7    | ...                                         | `D`           |
| 8    | ...                                         | `:`           |
| 9    | ...                                         | `C`           |
| 10   | ...                                         | `2`           |
| 11   | ...                                         | `:`           |
| 12   | ...                                         | `F`           |
| 13   | ...                                         | `D`           |
| 14   | ...                                         | `:`           |
| 15   | ...                                         | `E`           |
| 16   | ...                                         | `D`           |
| 17   | ...                                         | `:`           |
| 18   | ...                                         | `F`           |
| 19   | Mac address string                          | `6`           |

**Returns (bytes mode):**

| Byte | Description                                 | Example       |
| ---- | ------------------------------------------- | ------------- |
| 0    | Length of the message (excluding this byte) | `7`           |
| 1    | Command ID (see commands from ESP)          | `MAC_ADDRESS` |
| 2    | Mac address high byte                       | `0xBC`        |
| 3    | ...                                         | `0xDD`        |
| 4    | ...                                         | `0xC2`        |
| 5    | ...                                         | `0xFD`        |
| 6    | ...                                         | `0xED`        |
| 7    | Mac address low byte                        | `0xF6`        |

[Back to command list](#Commands-overview)

### WIFI_GET_CONFIG

This command returns the Wi-Fi station status.

| Byte | Description                                 | Example           |
| ---- | ------------------------------------------- | ----------------- |
| 0    | Length of the message (excluding this byte) | `1`               |
| 1    | Command ID (see commands to ESP)            | `WIFI_GET_CONFIG` |

**Returns:**

| Byte | Description                                      | Example       |
| ---- | ------------------------------------------------ | ------------- |
| 0    | Length of the message (excluding this byte)      | `2`           |
| 1    | Command ID (see commands from ESP)               | `WIFI_CONFIG` |
| 2    | Access point config                              | `%zzzzzwas`   |
|      | s: Wi-Fi station status (0: disable / 1: enable) |               |
|      | a: access point status (0: disable / 1: enable)  |               |
|      | w: web server status (0: disable / 1: enable)    |               |
|      | z: reserved for future use, must be set to zero  |               |

[Back to command list](#Commands-overview)

---

### WIFI_SET_CONFIG

This command sets the Wi-Fi station, access point and web server configuration / status.

| Byte | Description                                      | Example           |
| ---- | ------------------------------------------------ | ----------------- |
| 0    | Length of the message (excluding this byte)      | `2`               |
| 1    | Command ID (see commands to ESP)                 | `WIFI_SET_CONFIG` |
| 2    | Access point config                              | `%zzzzzwas`       |
|      | s: Wi-Fi station status (0: disable / 1: enable) |                   |
|      | a: access point status (0: disable / 1: enable)  |                   |
|      | w: web server status (0: disable / 1: enable)    |                   |
|      | z: reserved for future use, must be set to zero  |                   |

[Back to command list](#Commands-overview)

---

### WIFI_CONNECT

This command tries to connect to a registered Wi-Fi network.  
Wi-Fi is supposed to automatically connect on startup if an active registered network is configured, but this command can be used after a Wi-Fi connection error.  
If no network is set or if the Wi-Fi station is disabled (see [WIFI_SET_CONFIG](#WIFI_SET_CONFIG)), then no connection attempt will be started.  
This command is asynchronous; use [WIFI_GET_STATUS](#WIFI_GET_STATUS) to poll the connection state and last error.

| Byte | Description                                 | Example        |
| ---- | ------------------------------------------- | -------------- |
| 0    | Length of the message (excluding this byte) | `1`            |
| 1    | Command ID (see commands to ESP)            | `WIFI_CONNECT` |

**Compatibility:** This command is available on firmware version > 1.0.0

[Back to command list](#Commands-overview)

---

### PING_START

This command starts pinging the passed host name and returns the ping status (started correctly or error).  
If no number of pings is passed or if 0 is passed, then the default ping count will be 4.  
BAD_HOST is returned immediately and does not replace the last ping result.  
Use PING_GET_RESULT command to get ping result.

| Byte | Description                                          | Example      |
| ---- | ---------------------------------------------------- | ------------ |
| 0    | Length of the message (excluding this byte; 3 to 67) | `18`         |
| 1    | Command ID (see commands to ESP)                     | `PING_START` |
| 2    | Hostname string length (64 maximum)                  | `15`         |
| 3    | Hostname string                                      | `G`          |
| 4    | ...                                                  | `A`          |
| 5    | ...                                                  | `M`          |
| 6    | ...                                                  | `E`          |
| 7    | ...                                                  | `.`          |
| 8    | ...                                                  | `S`          |
| 9    | ...                                                  | `E`          |
| 10   | ...                                                  | `R`          |
| 11   | ...                                                  | `V`          |
| 12   | ...                                                  | `E`          |
| 13   | ...                                                  | `R`          |
| 14   | ...                                                  | `.`          |
| 15   | ...                                                  | `N`          |
| 16   | ...                                                  | `E`          |
| 17   | ...                                                  | `T`          |
| 18   | Number of pings (4 recommended)                      | `3`          |

**Returns:**

| Byte | Description                                 | Example                      |
| ---- | ------------------------------------------- | ---------------------------- |
| 0    | Length of the message (excluding this byte) | `2`                          |
| 1    | Command ID (see commands from ESP)          | `PING_STATUS`                |
| 2    | Status code (see below)                     | `PING_START_STATUS::STARTED` |

**Status codes:**

| Value | PING_START_STATUS | Description                               |
| ----- | ----------------- | ----------------------------------------- |
| 0     | STARTED           | Started successfully                      |
| 1     | BUSY              | Ping already running                      |
| 2     | BAD_HOST          | Failed while resolving hostname           |
|       |                   | (could be because of no Wi-Fi connection) |
| 3     | START_FAILED      | Start failed                              |
| 4     | MALFORMED         | Malformed message                         |

**Compatibility:** This command is available on firmware version > 1.0.0

[Back to command list](#Commands-overview)

---

### PING_GET_RESULT

This command returns the last ping result: min, max and average round-trip time and number of timed-out ping requests.  
This command reports the current or last ping process state/result. Result bytes are returned only when status is DONE.  
Returned round-trip time is divided by 4 to fit in only 1 byte, so time precision is 4ms.

| Byte | Description                                 | Example           |
| ---- | ------------------------------------------- | ----------------- |
| 0    | Length of the message (excluding this byte) | `1`               |
| 1    | Command ID (see commands to ESP)            | `PING_GET_RESULT` |

**Returns:**

| Byte | Description                                                            | Example                    |
| ---- | ---------------------------------------------------------------------- | -------------------------- |
| 0    | Length of the message (excluding this byte)                            | `2` or `6`                 |
| 1    | Command ID (see commands from ESP)                                     | `PING_RESULT`              |
| 2    | Status code (see below)                                                | `PING_RESULT_STATUS::DONE` |
|      | _**the next bytes are returned only if execution status is 2 (done)**_ |                            |
| 3    | Minimum ping round-trip time (4ms precision)                           | `0x2D`                     |
| 4    | Maximum ping round-trip time (4ms precision)                           | `0x42`                     |
| 5    | Average ping round-trip time (4ms precision)                           | `0x37`                     |
| 6    | Number of timed-out ping requests                                      | `0x01`                     |

**Status codes:**

| Value | PING_RESULT_STATUS | Description                                     |
| ----- | ------------------ | ----------------------------------------------- |
| 0     | IDLE               | No ping request yet                             |
| 1     | RUNNING            | A ping is already/currently running             |
| 2     | DONE               | Last ping completed; result bytes are available |
| 3     | MALFORMED          | Malformed message                               |
| 4     | START_FAILED       | PING_START failed while starting ping process   |

**Compatibility:** This command is available on firmware version > 1.0.0

[Back to command list](#Commands-overview)

---

### AP_GET_SSID

This command asks the aceess point SSID.

| Byte | Description                                 | Example       |
| ---- | ------------------------------------------- | ------------- |
| 0    | Length of the message (excluding this byte) | `1`           |
| 1    | Command ID (see commands to ESP)            | `AP_GET_SSID` |

**Returns:**

| Byte | Description                                                          | Example |
| ---- | -------------------------------------------------------------------- | ------- |
| 0    | Length of the message (excluding this byte; 1 to 34)                 | `9`     |
| 1    | Command ID (see commands from ESP)                                   | `SSID`  |
|      | _**the next bytes are returned only if the access point is active**_ |         |
| 2    | SSID string length (max 32)                                          | `7`     |
| 3    | SSID string                                                          | `M`     |
| 4    | ...                                                                  | `Y`     |
| 5    | ...                                                                  | `_`     |
| 6    | ...                                                                  | `S`     |
| 7    | ...                                                                  | `S`     |
| 8    | ...                                                                  | `I`     |
| 9    | ...                                                                  | `D`     |

[Back to command list](#Commands-overview)

---

### AP_GET_IP_ADDRESS

This command asks for the access point IP address (if the access point is active).  
Returned message will use string format if the output format value is not provided or if provided value is different than 0 or 1.

| Byte    | Description                                                              | Example             |
| ------- | ------------------------------------------------------------------------ | ------------------- |
| 0       | Length of the message (excluding this byte)                              | `1` or `2`          |
| 1       | Command ID (see commands to ESP)                                         | `AP_GET_IP_ADDRESS` |
|         | _**the next byte is required if you want to specify the output format**_ |                     |
| 2 (opt) | Output format (0: string / 1: bytes)                                     | `0` or `1`          |

**Returns (string mode):**

| Byte | Description                                                          | Example      |
| ---- | -------------------------------------------------------------------- | ------------ |
| 0    | Length of the message (excluding this byte)                          | `1` or more  |
| 1    | Command ID (see commands from ESP)                                   | `IP_ADDRESS` |
|      | _**the next bytes are returned only if the access point is active**_ |              |
| 2    | IP address string length                                             | `11`         |
| 3    | IP address string                                                    | `1`          |
| 4    | ...                                                                  | `9`          |
| 5    | ...                                                                  | `2`          |
| 6    | ...                                                                  | `.`          |
| 7    | ...                                                                  | `1`          |
| 8    | ...                                                                  | `6`          |
| 9    | ...                                                                  | `8`          |
| 10   | ...                                                                  | `.`          |
| 11   | ...                                                                  | `4`          |
| 12   | ...                                                                  | `.`          |
| 13   | ...                                                                  | `1`          |

**Returns (bytes mode):**

| Byte | Description                                                          | Example      |
| ---- | -------------------------------------------------------------------- | ------------ |
| 0    | Length of the message (excluding this byte)                          | `1` or `5`   |
| 1    | Command ID (see commands from ESP)                                   | `IP_ADDRESS` |
|      | _**the next bytes are returned only if the access point is active**_ |              |
| 2    | IP address high byte                                                 | `0xC0`       |
| 3    | ...                                                                  | `0xA8`       |
| 4    | ...                                                                  | `0x04`       |
| 5    | IP address low byte                                                  | `0x01`       |

[Back to command list](#Commands-overview)

---

### RND_GET_BYTE

This command returns a random byte between 0 and 255.

| Byte | Description                                 | Example        |
| ---- | ------------------------------------------- | -------------- |
| 0    | Length of the message (excluding this byte) | `1`            |
| 1    | Command ID (see commands to ESP)            | `RND_GET_BYTE` |

**Returns:**

| Byte | Description                                 | Example    |
| ---- | ------------------------------------------- | ---------- |
| 0    | Length of the message (excluding this byte) | `2`        |
| 1    | Command ID (see commands from ESP)          | `RND_BYTE` |
| 2    | Random value between 0 and 255              | `0xAA`     |

[Back to command list](#Commands-overview)

---

### RND_GET_BYTE_RANGE

This command returns a random byte between custom min and max values.  
If the min value is greater than the max value, then the values will be reversed.  
A malformed command will always return 0.

| Byte | Description                                 | Example              |
| ---- | ------------------------------------------- | -------------------- |
| 0    | Length of the message (excluding this byte) | `3`                  |
| 1    | Command ID (see commands to ESP)            | `RND_GET_BYTE_RANGE` |
| 2    | Custom min value (0 to 254)                 | `0x00`               |
| 3    | Custom max value (1 to 255)                 | `0x80`               |

**Returns:**

| Byte | Description                                 | Example    |
| ---- | ------------------------------------------- | ---------- |
| 0    | Length of the message (excluding this byte) | `2`        |
| 1    | Command ID (see commands from ESP)          | `RND_BYTE` |
| 2    | Random value between 0 and 255              | `0x14`     |

[Back to command list](#Commands-overview)

---

### RND_GET_WORD

This command returns a random word between 0 and 65535.

| Byte | Description                                 | Example        |
| ---- | ------------------------------------------- | -------------- |
| 0    | Length of the message (excluding this byte) | `1`            |
| 1    | Command ID (see commands to ESP)            | `RND_GET_WORD` |

**Returns:**

| Byte | Description                                 | Example    |
| ---- | ------------------------------------------- | ---------- |
| 0    | Length of the message (excluding this byte) | `3`        |
| 1    | Command ID (see commands from ESP)          | `RND_WORD` |
| 2    | Random value high byte                      | `0xA7`     |
| 3    | Random value low byte                       | `0xEF`     |

[Back to command list](#Commands-overview)

---

### RND_GET_WORD_RANGE

This command returns a random word between custom min and max values.
If the min value is greater than the max value, then the values will be reversed.  
A malformed command will always return 0.

| Byte | Description                                 | Example              |
| ---- | ------------------------------------------- | -------------------- |
| 0    | Length of the message (excluding this byte) | `5`                  |
| 1    | Command ID (see commands to ESP)            | `RND_GET_WORD_RANGE` |
| 2    | Custom min value (0 to 65534) high byte     | `0x00`               |
| 3    | Custom min value (0 to 65534) low byte      | `0x00`               |
| 4    | Custom max value (1 to 65535) high byte     | `0x20`               |
| 5    | Custom max value (1 to 65535) low byte      | `0x00`               |

**Returns:**

| Byte | Description                                 | Example    |
| ---- | ------------------------------------------- | ---------- |
| 0    | Length of the message (excluding this byte) | `3`        |
| 1    | Command ID (see commands from ESP)          | `RND_WORD` |
| 2    | Random value high byte                      | `0x06`     |
| 3    | Random value low byte                       | `0x82`     |

[Back to command list](#Commands-overview)

---

### SERVER_GET_STATUS

This command asks the server status.

| Byte | Description                                 | Example             |
| ---- | ------------------------------------------- | ------------------- |
| 0    | Length of the message (excluding this byte) | `1`                 |
| 1    | Command ID (see commands to ESP)            | `SERVER_GET_STATUS` |

**Returns:**

| Byte | Description                                 | Example                    |
| ---- | ------------------------------------------- | -------------------------- |
| 0    | Length of the message (excluding this byte) | `2`                        |
| 1    | Command ID (see commands from ESP)          | `SERVER_STATUS`            |
| 2    | Server status (see below)                   | `SERVER_STATUS::CONNECTED` |

**Server status:**

| Value | SERVER_STATUS | Description  |
| ----- | ------------- | ------------ |
| 0     | DISCONNECTED  | Disconnected |
| 1     | CONNECTED     | Connected    |

[Back to command list](#Commands-overview)

---

### SERVER_GET_PING

**This command is deprecated and shouldn't be used anymore.**  
**Use SERVER_PING_START or PING_START instead.**

This command pings the server and returns the min, max and average round-trip time and number of timed-out ping requests.  
If another ping is already in progress, the command will be ignored.  
Returned round-trip time is divided by 4 to fit in only 1 byte, so time precision is 4ms.  
If no number of pings is passed or if 0 is passed, then the default ping count will be 4.

| Byte    | Description                                                                | Example           |
| ------- | -------------------------------------------------------------------------- | ----------------- |
| 0       | Length of the message (excluding this byte; 1 or 2)                        | `1` or `2`        |
| 1       | Command ID (see commands to ESP)                                           | `SERVER_GET_PING` |
|         | _**the next byte is required if you want to specify the number of pings**_ |                   |
| 2 (opt) | Number of pings                                                            | `4`               |
|         | _**if 0 is passed, this will perform 4 pings by default**_                 |                   |

**Returns:**

Following message will be sent if server hostname couldn't be resolved or is empty:

| Byte | Description                                 | Example       |
| ---- | ------------------------------------------- | ------------- |
| 0    | Length of the message (excluding this byte) | `1`           |
| 1    | Command ID (see commands from ESP)          | `SERVER_PING` |

Following message will be sent after ping:

| Byte | Description                                  | Example       |
| ---- | -------------------------------------------- | ------------- |
| 0    | Length of the message (excluding this byte)  | `5`           |
| 1    | Command ID (see commands from ESP)           | `SERVER_PING` |
| 2    | Minimum ping round-trip time (4ms precision) | `0x2D`        |
| 3    | Maximum ping round-trip time (4ms precision) | `0x42`        |
| 4    | Average ping round-trip time (4ms precision) | `0x37`        |
| 5    | Number of timed-out ping requests            | `0x01`        |

[Back to command list](#Commands-overview)

---

### SERVER_PING_START

This command starts pinging the server host name and returns the ping status (started correctly or error).  
If no number of pings is passed or if 0 is passed, then the default ping count will be 4.  
BAD_HOST is returned immediately and does not replace the last ping result.  
Use PING_GET_RESULT command to get ping result.

| Byte    | Description                                                                | Example             |
| ------- | -------------------------------------------------------------------------- | ------------------- |
| 0       | Length of the message (excluding this byte; 1 or 2)                        | `1` or `2`          |
| 1       | Command ID (see commands to ESP)                                           | `SERVER_PING_START` |
|         | _**the next byte is required if you want to specify the number of pings**_ |                     |
| 2 (opt) | Number of pings                                                            | `3`                 |
|         | _**if 0 is passed, this will perform 4 pings by default**_                 |                     |

**Returns:**

| Byte | Description                                        | Example                      |
| ---- | -------------------------------------------------- | ---------------------------- |
| 0    | Length of the message (excluding this byte)        | `2`                          |
| 1    | Command ID (see commands from ESP)                 | `PING_STATUS`                |
| 2    | Status code (see [PING_START_STATUS](#PING_START)) | `PING_START_STATUS::STARTED` |

**Compatibility:** This command is available on firmware version > 1.0.0

[Back to command list](#Commands-overview)

---

### SERVER_SET_PROTOCOL

This command sets the protocol to be use when talking to game server.

| Byte | Description                                 | Example               |
| ---- | ------------------------------------------- | --------------------- |
| 0    | Length of the message (excluding this byte) | `2`                   |
| 1    | Command ID (see commands to ESP)            | `SERVER_SET_PROTOCOL` |
| 2    | Protocol value (see below)                  | `PROTOCOL::UDP`       |

**Protocol values:**

| Value | PROTOCOL | Description      |
| ----- | -------- | ---------------- |
| 0     | TCP      | TCP              |
| 1     | TCP_S    | TCP Secured      |
| 2     | UDP      | UDP              |
| 3     | UDP_POOL | UDP Address pool |

**TCP message format**

When using the TCP protocol, data sent by the server must be framed.  
TCP is a byte stream protocol: it guarantees that bytes are received in order, but it does not preserve message boundaries.  
A single server write may be received in multiple chunks, and multiple writes may be received together.  
For this reason, each application message sent by the server to the ESP must use the following format:

`[length][payload]`

- length: 1 byte, payload size in bytes. Valid range: 1 to 254.
- payload: raw message data, exactly length bytes.

Example: `0x03 0xAA 0xBB 0xCC 0x02 0x10 0x20`

| Byte(s)          | Meaning                        |
| ---------------- | ------------------------------ |
| `0x03`           | First payload length: 3 bytes  |
| `0xAA 0xBB 0xCC` | First payload                  |
| `0x02`           | Second payload length: 2 bytes |
| `0x10 0x20`      | Second payload                 |

This contains two messages:

- Message 1: `0xAA 0xBB 0xCC`
- Message 2: `0x10 0x20`

Multiple framed messages may be sent back-to-back in the same TCP stream.  
The ESP reconstructs each framed message before forwarding its payload to the NES.

[Back to command list](#Commands-overview)

---

### SERVER_GET_SETTINGS

This command returns the current server settings (hostname and port).

| Byte | Description                                 | Example               |
| ---- | ------------------------------------------- | --------------------- |
| 0    | Length of the message (excluding this byte) | `1`                   |
| 1    | Command ID (see commands to ESP)            | `SERVER_GET_SETTINGS` |

**Returns:**

| Byte | Description                                                         | Example           |
| ---- | ------------------------------------------------------------------- | ----------------- |
| 0    | Length of the message (excluding this byte; 1 or 5+)                | `19`              |
| 1    | Command ID (see commands from ESP)                                  | `SERVER_SETTINGS` |
|      | _**next bytes are returned if a server hostname AND port are set**_ |                   |
| 2    | Port high byte                                                      | `0x0B`            |
| 3    | Port low byte                                                       | `0xB8`            |
| 4    | Hostname string length (64 maximum)                                 | `15`              |
| 5    | Hostname string                                                     | `G`               |
| 6    | ...                                                                 | `A`               |
| 7    | ...                                                                 | `M`               |
| 8    | ...                                                                 | `E`               |
| 9    | ...                                                                 | `.`               |
| 10   | ...                                                                 | `S`               |
| 11   | ...                                                                 | `E`               |
| 12   | ...                                                                 | `R`               |
| 13   | ...                                                                 | `V`               |
| 14   | ...                                                                 | `E`               |
| 15   | ...                                                                 | `R`               |
| 16   | ...                                                                 | `.`               |
| 17   | ...                                                                 | `N`               |
| 18   | ...                                                                 | `E`               |
| 19   | ...                                                                 | `T`               |

[Back to command list](#Commands-overview)

---

### SERVER_SET_SETTINGS

This command sets the current server settings (hostname and port).  
It doesn't overwrite values set in the Rainbow Net configuration file.

| Byte | Description                                                                  | Example               |
| ---- | ---------------------------------------------------------------------------- | --------------------- |
| 0    | Length of the message (excluding this byte; 1 or 5+)                         | `14`                  |
| 1    | Command ID (see commands to ESP)                                             | `SERVER_SET_SETTINGS` |
|      | _**next bytes are sent only to configure current server hostname and port**_ |                       |
|      | _**set message length to 1 to clear current settings**_                      |                       |
| 2    | Port high byte                                                               | `0x0B`                |
| 3    | Port low byte                                                                | `0xB8`                |
| 4    | Hostname string length (64 maximum)                                          | `10`                  |
| 5    | Hostname string                                                              | `S`                   |
| 6    | ...                                                                          | `E`                   |
| 7    | ...                                                                          | `R`                   |
| 8    | ...                                                                          | `V`                   |
| 9    | ...                                                                          | `E`                   |
| 10   | ...                                                                          | `R`                   |
| 11   | ...                                                                          | `.`                   |
| 12   | ...                                                                          | `N`                   |
| 13   | ...                                                                          | `E`                   |
| 14   | ...                                                                          | `T`                   |

[Back to command list](#Commands-overview)

---

### SERVER_GET_SAVED_SETTINGS

This command returns the server settings (hostname and port) from the Rainbow Net configuration file.

| Byte | Description                                 | Example                     |
| ---- | ------------------------------------------- | --------------------------- |
| 0    | Length of the message (excluding this byte) | `1`                         |
| 1    | Command ID (see commands to ESP)            | `SERVER_GET_SAVED_SETTINGS` |

**Returns:**

| Byte | Description                                                  | Example           |
| ---- | ------------------------------------------------------------ | ----------------- |
| 0    | Length of the message (excluding this byte; 1 or 5+)         | `19`              |
| 1    | Command ID (see commands from ESP)                           | `SERVER_SETTINGS` |
|      | _**next bytes are returned if a server hostname**_           |                   |
|      | _**AND port are set in the Rainbow Net configuration file**_ |                   |
| 2    | Port high byte                                               | `0x0B`            |
| 3    | Port low byte                                                | `0xB8`            |
| 4    | Hostname string length (64 maximum)                          | `15`              |
| 5    | Hostname string                                              | `G`               |
| 6    | ...                                                          | `A`               |
| 7    | ...                                                          | `M`               |
| 8    | ...                                                          | `E`               |
| 9    | ...                                                          | `.`               |
| 10   | ...                                                          | `S`               |
| 11   | ...                                                          | `E`               |
| 12   | ...                                                          | `R`               |
| 13   | ...                                                          | `V`               |
| 14   | ...                                                          | `E`               |
| 15   | ...                                                          | `R`               |
| 16   | ...                                                          | `.`               |
| 17   | ...                                                          | `N`               |
| 18   | ...                                                          | `E`               |
| 19   | ...                                                          | `T`               |

[Back to command list](#Commands-overview)

---

### SERVER_SET_SAVED_SETTINGS

This command sets the server settings (hostname and port) to the Rainbow Net configuration file, and sets them as active.

| Byte | Description                                                          | Example                     |
| ---- | -------------------------------------------------------------------- | --------------------------- |
| 0    | Length of the message (excluding this byte; 1 or 5+)                 | `19`                        |
| 1    | Command ID (see commands to ESP)                                     | `SERVER_SET_SAVED_SETTINGS` |
|      | _**next bytes are sent only to configure server hostname and port**_ |                             |
|      | _**set message length to 1 to clear saved settings**_                |                             |
| 2    | Port high byte                                                       | `0x0B`                      |
| 3    | Port low byte                                                        | `0xB8`                      |
| 4    | Hostname string length (64 maximum)                                  | `15`                        |
| 5    | Hostname string                                                      | `G`                         |
| 6    | ...                                                                  | `A`                         |
| 7    | ...                                                                  | `M`                         |
| 8    | ...                                                                  | `E`                         |
| 9    | ...                                                                  | `.`                         |
| 10   | ...                                                                  | `S`                         |
| 11   | ...                                                                  | `E`                         |
| 12   | ...                                                                  | `R`                         |
| 13   | ...                                                                  | `V`                         |
| 14   | ...                                                                  | `E`                         |
| 15   | ...                                                                  | `R`                         |
| 16   | ...                                                                  | `.`                         |
| 17   | ...                                                                  | `N`                         |
| 18   | ...                                                                  | `E`                         |
| 19   | ...                                                                  | `T`                         |

[Back to command list](#Commands-overview)

---

### SERVER_RESTORE_SAVED_SETTINGS

This command sets the current server settings (hostname and port) to what is defined in the Rainbow Net configuration file.

| Byte | Description                                 | Example                         |
| ---- | ------------------------------------------- | ------------------------------- |
| 0    | Length of the message (excluding this byte) | `1`                             |
| 1    | Command ID (see commands to ESP)            | `SERVER_RESTORE_SAVED_SETTINGS` |

[Back to command list](#Commands-overview)

---

### SERVER_CONNECT

When using TCP protocol, this command conects to the server.  
When using UDP protocol, this command starts the UDP server on the ESP side using a random port between 49152 and 65535.

| Byte | Description                                 | Example          |
| ---- | ------------------------------------------- | ---------------- |
| 0    | Length of the message (excluding this byte) | `1`              |
| 1    | Command ID (see commands to ESP)            | `SERVER_CONNECT` |

[Back to command list](#Commands-overview)

---

### SERVER_DISCONNECT

When using TCP protocol, this command disconnects from server.  
When using UDP protocol, this command stops the UDP server on the ESP side.

| Byte | Description                                 | Example             |
| ---- | ------------------------------------------- | ------------------- |
| 0    | Length of the message (excluding this byte) | `1`                 |
| 1    | Command ID (see commands to ESP)            | `SERVER_DISCONNECT` |

[Back to command list](#Commands-overview)

---

### SERVER_SEND_MESSAGE

This command sends a message to the server.

| Byte | Description                                 | Example               |
| ---- | ------------------------------------------- | --------------------- |
| 0    | Length of the message (excluding this byte) | `30`                  |
| 1    | Command ID (see commands to ESP)            | `SERVER_SEND_MESSAGE` |
| 2    | Data                                        | `0xAA`                |
| ...  | Data                                        | `0x12`                |
| 30   | Data                                        | `0xE9`                |

[Back to command list](#Commands-overview)

---

### UDP_ADDR_POOL_CLEAR

This command clears the UDP address pool.

| Byte | Description                                 | Example               |
| ---- | ------------------------------------------- | --------------------- |
| 0    | Length of the message (excluding this byte) | `1`                   |
| 1    | Command ID (see commands to ESP)            | `UDP_ADDR_POOL_CLEAR` |

[Back to command list](#Commands-overview)

---

### UDP_ADDR_POOL_ADD

This command adds an IP address to the UDP address pool.  
If the address is already registered, then it's not added again.  
You can register a maximum of 16 addresses.  
If the command is incorrect, then the command will be ignored.

| Byte | Description                                           | Example             |
| ---- | ----------------------------------------------------- | ------------------- |
| 0    | Length of the message (excluding this byte; 10 to 19) | `13`                |
| 1    | Command ID (see commands to ESP)                      | `UDP_ADDR_POOL_ADD` |
| 2    | Port high byte                                        | `0x0B`              |
| 3    | Port low byte                                         | `0xB8`              |
| 4    | IP address string length                              | `9`                 |
| 5    | IP address string                                     | `2`                 |
| 6    | ...                                                   | `.`                 |
| 7    | ...                                                   | `3`                 |
| 8    | ...                                                   | `.`                 |
| 9    | ...                                                   | `7`                 |
| 10   | ...                                                   | `.`                 |
| 11   | ...                                                   | `1`                 |
| 12   | ...                                                   | `1`                 |
| 13   | ...                                                   | `7`                 |

[Back to command list](#Commands-overview)

---

### UDP_ADDR_POOL_REMOVE

This command removes an IP address from the UDP address pool.  
If the command is incorrect, then the command will be ignored.

| Byte | Description                                 | Example                |
| ---- | ------------------------------------------- | ---------------------- |
| 0    | Length of the message (excluding this byte) | `11`                   |
| 1    | Command ID (see commands to ESP)            | `UDP_ADDR_POOL_REMOVE` |
| 2    | Port high byte                              | `0x0B`                 |
| 3    | Port low byte                               | `0xB8`                 |
| 4    | IP address string length                    | `9`                    |
| 5    | IP address string                           | `2`                    |
| 6    | ...                                         | `.`                    |
| 7    | ...                                         | `3`                    |
| 8    | ...                                         | `.`                    |
| 9    | ...                                         | `7`                    |
| 10   | ...                                         | `.`                    |
| 11   | ...                                         | `1`                    |
| 12   | ...                                         | `1`                    |
| 13   | ...                                         | `7`                    |

[Back to command list](#Commands-overview)

---

### UDP_ADDR_POOL_SEND_MESSAGE

This command sends a message to all the addresses registered in the UDP address pool.

| Byte | Description                                 | Example                      |
| ---- | ------------------------------------------- | ---------------------------- |
| 0    | Length of the message (excluding this byte) | `30`                         |
| 1    | Command ID (see commands to ESP)            | `UDP_ADDR_POOL_SEND_MESSAGE` |
| 2    | Data                                        | `0xAA`                       |
| ...  | Data                                        | `0x12`                       |
| 30   | Data                                        | `0xE9`                       |

[Back to command list](#Commands-overview)

---

### NETWORK_SCAN

This command scans the networks around and returns the number of networks found.  
By default, the request is synchronous and doesn't show hidden networks.  
If the request is asynchronous, then the command doesn't return anything.

| Byte    | Description                                         | Example        |
| ------- | --------------------------------------------------- | -------------- |
| 0       | Length of the message (excluding this byte)         | `1` to `3`     |
| 1       | Command ID (see commands to ESP)                    | `NETWORK_SCAN` |
| 2 (opt) | Asynchronous request (0: no / 1: yes, default to 0) | `0`            |
| 3 (opt) | Show hidden networks (0: no / 1: yes, default to 0) | `0`            |

**Returns (only if request is synchronous):**

| Byte | Description                                 | Example               |
| ---- | ------------------------------------------- | --------------------- |
| 0    | Length of the message (excluding this byte) | `2`                   |
| 1    | Command ID (see commands from ESP)          | `NETWORK_SCAN_RESULT` |
| 2    | Network count                               | `3`                   |

**Notes:**

- 0xFE (-2) is returned if the scan failed.
- any positive value (including 0) corresponds to the number of networks found.

[Back to command list](#Commands-overview)

---

### NETWORK_GET_SCAN_RESULT

This command returns the result of the last scan.

| Byte | Description                                 | Example                   |
| ---- | ------------------------------------------- | ------------------------- |
| 0    | Length of the message (excluding this byte) | `1`                       |
| 1    | Command ID (see commands to ESP)            | `NETWORK_GET_SCAN_RESULT` |

**Returns:**

| Byte | Description                                 | Example               |
| ---- | ------------------------------------------- | --------------------- |
| 0    | Length of the message (excluding this byte) | `2`                   |
| 1    | Command ID (see commands from ESP)          | `NETWORK_SCAN_RESULT` |
| 2    | Network count                               | `3`                   |

**Notes:**

- 0xFF (-1) is returned if the scan is still running.
- 0xFE (-2) is returned if the scan failed.
- any positive value (including 0) corresponds to the number of networks found.

[Back to command list](#Commands-overview)

---

### NETWORK_GET_SCANNED_DETAILS

This command returns the network details (SSID, Channel, RSSI, hidden state, encryption type) of a scanned network referenced by the passed ID.  
An empty message will be sent if the passed ID is not valid.

| Byte | Description                                 | Example                       |
| ---- | ------------------------------------------- | ----------------------------- |
| 0    | Length of the message (excluding this byte) | `2`                           |
| 1    | Command ID (see commands to ESP)            | `NETWORK_GET_SCANNED_DETAILS` |
| 2    | Network ID                                  | `1`                           |

**Returns:**

| Byte | Description                                                    | Example                     |
| ---- | -------------------------------------------------------------- | --------------------------- |
| 0    | Length of the message (excluding this byte; 1 to 41)           | `13`                        |
| 1    | Command ID (see commands from ESP)                             | `NETWORK_SCANNED_DETAILS`   |
|      | _**next bytes are sent only if the network ID sent is valid**_ |                             |
| 2    | Encryption type                                                | `4` (see below for details) |
| 3    | RSSI (absolute value)                                          | `0x47` (means -70 DbM)      |
| 7    | Channel high byte                                              | `0x01`                      |
| 5    | Channel                                                        | `0x00`                      |
| 6    | Channel                                                        | `0x00`                      |
| 4    | Channel low byte                                               | `0x00`                      |
| 8    | Hidden? (0: no / 1: yes)                                       | `0`                         |
| 9    | SSID string length (max 32)                                    | `4`                         |
| 10   | SSID string                                                    | `S`                         |
| 11   | ...                                                            | `S`                         |
| 12   | ...                                                            | `I`                         |
| 13   | ...                                                            | `D`                         |

**Encryption types:**

| Value | NETWORK_ENCRYPTION_TYPES | Description      |
| ----- | ------------------------ | ---------------- |
| 2     | WPA_PSK                  | WPA / PSK        |
| 4     | WPA2_PSK                 | WPA2 / PSK       |
| 5     | WEP                      | WEP              |
| 7     | OPEN_NETWORK             | open network     |
| 8     | WPA_WPA2_PSK             | WPA / WPA2 / PSK |

[Back to command list](#Commands-overview)

---

### NETWORK_GET_REGISTERED

The Rainbow Net configuration file can hold up to 3 network settings.  
This command returns 1 or 0 if an SSID/password is registered or not for each network.

| Byte | Description                                 | Example                  |
| ---- | ------------------------------------------- | ------------------------ |
| 0    | Length of the message (excluding this byte) | `1`                      |
| 1    | Command ID (see commands to ESP)            | `NETWORK_GET_REGISTERED` |

**Returns:**

| Byte | Description                                 | Example              |
| ---- | ------------------------------------------- | -------------------- |
| 0    | Length of the message (excluding this byte) | `4`                  |
| 1    | Command ID (see commands from ESP)          | `NETWORK_REGISTERED` |
| 2    | Network 1 status                            | `1`                  |
| 3    | Network 2 status                            | `1`                  |
| 4    | Network 3 status                            | `0`                  |

[Back to command list](#Commands-overview)

---

### NETWORK_GET_REGISTERED_DETAILS

The Rainbow Net configuration file can hold up to 3 network settings.  
This command returns the SSID and password of the requested configuration network.

| Byte | Description                                 | Example                          |
| ---- | ------------------------------------------- | -------------------------------- |
| 0    | Length of the message (excluding this byte) | `2`                              |
| 1    | Command ID (see commands to ESP)            | `NETWORK_GET_REGISTERED_DETAILS` |
| 2    | Network ID (0 or 1 or 2)                    | `0`                              |

**Returns:**

| Byte | Description                                                | Example                      |
| ---- | ---------------------------------------------------------- | ---------------------------- |
| 0    | Length of the message (excluding this byte; 1 to 100)      | `16`                         |
| 1    | Command ID (see commands from ESP)                         | `NETWORK_REGISTERED_DETAILS` |
|      | _**next bytes are sent only if the requested network ID**_ |                              |
|      | _**is valid and a network registered**_                    |                              |
| 2    | Network active flag (0: inactive / 1: active)              | `0`                          |
| 3    | SSID string length (max 32)                                | `4`                          |
| 4    | SSID string                                                | `S`                          |
| 5    | ...                                                        | `S`                          |
| 6    | ...                                                        | `I`                          |
| 7    | ...                                                        | `D`                          |
| 8    | PASSWORD string length (max 64)                            | `8`                          |
| 9    | PASSWORD string                                            | `P`                          |
| 10   | ...                                                        | `A`                          |
| 11   | ...                                                        | `S`                          |
| 12   | ...                                                        | `S`                          |
| 13   | ...                                                        | `W`                          |
| 14   | ...                                                        | `O`                          |
| 15   | ...                                                        | `R`                          |
| 16   | ...                                                        | `D`                          |

[Back to command list](#Commands-overview)

---

### NETWORK_REGISTER

The Rainbow Net configuration can hold up to 3 network settings.  
If the network ID is invalid then the request is ignored.  
This command registers a network in one of the spots.  
Current ESP Wi-Fi settings will be reset to take in account modification immediately.  
Only one network can be active at a time.

| Byte | Description                                           | Example            |
| ---- | ----------------------------------------------------- | ------------------ |
| 0    | Length of the message (excluding this byte; 7 to 101) | `17`               |
| 1    | Command ID (see commands to ESP)                      | `NETWORK_REGISTER` |
| 2    | Network ID (0 or 1 or 2)                              | `0`                |
| 3    | Network active flag (0: inactive / 1: active)         | `0`                |
| 4    | SSID string length (max 32)                           | `4`                |
| 5    | SSID string                                           | `S`                |
| 6    | ...                                                   | `S`                |
| 7    | ...                                                   | `I`                |
| 8    | ...                                                   | `D`                |
| 9    | PASSWORD string length (max 64)                       | `8`                |
| 10   | PASSWORD string                                       | `P`                |
| 11   | ...                                                   | `A`                |
| 12   | ...                                                   | `S`                |
| 13   | ...                                                   | `S`                |
| 14   | ...                                                   | `W`                |
| 15   | ...                                                   | `O`                |
| 16   | ...                                                   | `R`                |
| 17   | ...                                                   | `D`                |

**Notes:**

- Strings can only use ASCII characters between 0x20 to 0x7E.
- SSID is 32 characters max.
- Password is 64 characters max.
- If the active flag is set to `1`, then it will be set to `0` for other networks.

[Back to command list](#Commands-overview)

---

### NETWORK_UNREGISTER

The Rainbow Net configuration file can hold up to 3 network settings.  
If the network ID is invalid then the request is ignored.  
This command unregister a network by:

- setting its active flag to 0 (inactive)
- setting its SSID to an empty string
- setting its password to an empty string

| Byte | Description                                 | Example              |
| ---- | ------------------------------------------- | -------------------- |
| 0    | Length of the message (excluding this byte) | `2`                  |
| 1    | Command ID (see commands to ESP)            | `NETWORK_UNREGISTER` |
| 2    | Network ID                                  | `0`                  |

[Back to command list](#Commands-overview)

---

### NETWORK_SET_ACTIVE

This command sets the active network.  
If the network ID is invalid then the request is ignored.  
If the active flag is set to `1`, then it will be set to `0` for other networks.  
Current ESP Wi-Fi settings will be reset to take in account modification immediately.

| Byte | Description                                   | Example              |
| ---- | --------------------------------------------- | -------------------- |
| 0    | Length of the message (excluding this byte)   | `3`                  |
| 1    | Command ID (see commands to ESP)              | `NETWORK_SET_ACTIVE` |
| 2    | Network ID                                    | `0`                  |
| 3    | Network active flag (0: inactive / 1: active) | `0`                  |

[Back to command list](#Commands-overview)

---

## File commands details

Files management can be a bit tricky.  
They can be accessed in **auto mode** or in **manual mode**.

- **auto mode** allows you to use predefined folders and files using simple IDs
- **manual mode** allows you to use absolute paths and file names

**Auto mode** is recommended since it makes messages shorter and easier to read, however **manual mode** can be useful in specific situations.

Manual names and paths follow these rules:

- Each file or directory name is 1 to 19 bytes, including any extension. Names are ASCII and may contain only `A-Z`, `a-z`, `0-9`, `_`, `-` and `.`.
- Extensions are optional and have no separate length limit. Empty names, `.` and `..` are invalid, and a name must not end with `.`.
- Paths are absolute, begin at `/` and use `/` as the separator. A complete path is limited to 120 bytes, including the initial slash and all separators.
- Empty components and a trailing slash are invalid, except that `/` is valid. There is no separate depth limit.
- The firmware validates paths strictly. It does not truncate, clean or normalize them.
- Case is preserved. ESP flash is case-sensitive; SD card is case-insensitive.
- The maximum file size is 2,147,483,647 bytes.

Entries with non-conforming names created outside Rainbow, such as System Volume Information on external storage, may remain visible in the web application, but their management actions are disabled. FILE_GET_LIST omits these entries, and binary file commands reject their paths.

### File paths

File paths for **auto mode** are defined as follow.

| Value | FILE_PATHS | Description                                 |
| ----- | ---------- | ------------------------------------------- |
| 0     | SAVE       | Can be used to load/save game data          |
| 1     | ROMS       | Can be used to dump/flash ROMS, patches     |
| 2     | USER       | Can be used to read/write data for the user |

### File config

| Description                                     | Format      |
| ----------------------------------------------- | ----------- |
| Config                                          | `%zzzzzzdm` |
| m: access mode (0: auto / 1: manual)            |             |
| d: drive (0: ESP Flash / 1: SD card)            |             |
| z: reserved for future use, must be set to zero |             |

### FILE_OPEN

This command opens a file as the working file.  
It can be used in auto mode (using predefined path index and filename index) or in manual mode (using path/filename string).  
If another file is already opened, then it will be closed, but only if the provided arguments are valid and allows to open a file.  
If the file does not exists, an empty one will be created.  
If the same file is already opened, then the file cursor will be reset to 0.

Message first bytes:

| Byte | Description                                 | Example     |
| ---- | ------------------------------------------- | ----------- |
| 0    | Length of the message (excluding this byte) | `4` or more |
| 1    | Command ID (see commands to ESP)            | `FILE_OPEN` |
| 2    | Config (see [FILE_CONFIG](#File-config))    | `%zzzzzzdm` |

Using **auto mode**:

| Byte | Description                                | Example            |
| ---- | ------------------------------------------ | ------------------ |
| 3    | Path index (see [FILE_PATHS](#File-paths)) | `FILE_PATHS::SAVE` |
| 4    | File index (0 to 63)                       | `5`                |

Using **manual mode**:

| Byte | Description                      | Example |
| ---- | -------------------------------- | ------- |
| 3    | File string length (maximum 120) | `13`    |
| 4    | File string                      | `/`     |
| 5    | ...                              | `d`     |
| 6    | ...                              | `i`     |
| 7    | ...                              | `r`     |
| 8    | ...                              | `/`     |
| 9    | ...                              | `f`     |
| 10   | ...                              | `i`     |
| 11   | ...                              | `l`     |
| 12   | ...                              | `e`     |
| 13   | ...                              | `.`     |
| 14   | ...                              | `e`     |
| 15   | ...                              | `x`     |
| 16   | ...                              | `t`     |

[Back to command list](#Commands-overview)

---

### FILE_CLOSE

This command closes the working file.

| Byte | Description                                 | Example      |
| ---- | ------------------------------------------- | ------------ |
| 0    | Length of the message (excluding this byte) | `1`          |
| 1    | Command ID (see commands to ESP)            | `FILE_CLOSE` |

[Back to command list](#Commands-overview)

---

### FILE_STATUS

This command returns the working file status.  
It can be used in auto mode (using predefined path index and filename index) or in manual mode (using path/filename string).

| Byte | Description                                 | Example       |
| ---- | ------------------------------------------- | ------------- |
| 0    | Length of the message (excluding this byte) | `1`           |
| 1    | Command ID (see commands to ESP)            | `FILE_STATUS` |

**Returns:**

If a file is currently opened, the returned status details will be the same as the parameters used in the **FILE_OPEN** command to open the file.

Message first bytes:

| Byte | Description                                                     | Example       |
| ---- | --------------------------------------------------------------- | ------------- |
| 0    | Length of the message (excluding this byte)                     | `2` or more   |
| 1    | Command ID (see commands from ESP)                              | `FILE_STATUS` |
| 2    | File status (0: no file opened / 1: a file is currently opened) | `0` or `1`    |
|      | _**next bytes are sent only if a file is currently opened**_    |               |
| 3    | Config (see [FILE_CONFIG](#File-config))                        | `%zzzzzzdm`   |

If file is opened in **auto mode**:

| Byte | Description                                | Example            |
| ---- | ------------------------------------------ | ------------------ |
| 4    | Path index (see [FILE_PATHS](#File-paths)) | `FILE_PATHS::SAVE` |
| 5    | File index (0 to 63)                       | `5`                |

If file is opened in **manual mode**:

| Byte | Description                      | Example |
| ---- | -------------------------------- | ------- |
| 4    | File string length (maximum 120) | `13`    |
| 5    | File string                      | `/`     |
| 6    | ...                              | `d`     |
| 7    | ...                              | `i`     |
| 8    | ...                              | `r`     |
| 9    | ...                              | `/`     |
| 10   | ...                              | `f`     |
| 11   | ...                              | `i`     |
| 12   | ...                              | `l`     |
| 13   | ...                              | `e`     |
| 14   | ...                              | `.`     |
| 15   | ...                              | `e`     |
| 16   | ...                              | `x`     |
| 17   | ...                              | `t`     |

[Back to command list](#Commands-overview)

---

### FILE_EXISTS

This command checks if a file exists.  
It can be used in auto mode (using predefined path index and filename index) or in manual mode (using path/filename string).  
It returns 1 if the file exists, or 0 if it doesn't.

Message first bytes:

| Byte | Description                                 | Example       |
| ---- | ------------------------------------------- | ------------- |
| 0    | Length of the message (excluding this byte) | `4` or more   |
| 1    | Command ID (see commands to ESP)            | `FILE_EXISTS` |
| 2    | Config (see [FILE_CONFIG](#File-config))    | `%zzzzzzdm`   |

Using **auto mode**:

| Byte | Description                                | Example            |
| ---- | ------------------------------------------ | ------------------ |
| 3    | Path index (see [FILE_PATHS](#File-paths)) | `FILE_PATHS::SAVE` |
| 4    | File index (0 to 63)                       | `5`                |

Using **manual mode**:

| Byte | Description                      | Example |
| ---- | -------------------------------- | ------- |
| 3    | File string length (maximum 120) | `13`    |
| 4    | File string                      | `/`     |
| 5    | ...                              | `d`     |
| 6    | ...                              | `i`     |
| 7    | ...                              | `r`     |
| 8    | ...                              | `/`     |
| 9    | ...                              | `f`     |
| 10   | ...                              | `i`     |
| 11   | ...                              | `l`     |
| 12   | ...                              | `e`     |
| 13   | ...                              | `.`     |
| 14   | ...                              | `e`     |
| 15   | ...                              | `x`     |
| 16   | ...                              | `t`     |

**Returns:**

| Byte | Description                                           | Example       |
| ---- | ----------------------------------------------------- | ------------- |
| 0    | Length of the message (excluding this byte)           | `2`           |
| 1    | Command ID (see commands from ESP)                    | `FILE_EXISTS` |
| 2    | File status (0: file does not exist / 1: file exists) | `0` or `1`    |

[Back to command list](#Commands-overview)

---

### FILE_DELETE

This command deletes the corresponding file passed if it exists.  
It can be used in auto mode (using predefined path index and filename index) or in manual mode (using path/filename string).

Message first bytes:

| Byte | Description                                 | Example       |
| ---- | ------------------------------------------- | ------------- |
| 0    | Length of the message (excluding this byte) | `4` or more   |
| 1    | Command ID (see commands to ESP)            | `FILE_DELETE` |
| 2    | Config (see [FILE_CONFIG](#File-config))    | `%zzzzzzdm`   |

Using **auto mode**:

| Byte | Description                                | Example            |
| ---- | ------------------------------------------ | ------------------ |
| 3    | Path index (see [FILE_PATHS](#File-paths)) | `FILE_PATHS::SAVE` |
| 4    | File index (0 to 63)                       | `5`                |

Using **manual mode**:

| Byte | Description                      | Example |
| ---- | -------------------------------- | ------- |
| 3    | File string length (maximum 120) | `13`    |
| 4    | File string                      | `/`     |
| 5    | ...                              | `d`     |
| 6    | ...                              | `i`     |
| 7    | ...                              | `r`     |
| 8    | ...                              | `/`     |
| 9    | ...                              | `f`     |
| 10   | ...                              | `i`     |
| 11   | ...                              | `l`     |
| 12   | ...                              | `e`     |
| 13   | ...                              | `.`     |
| 14   | ...                              | `e`     |
| 15   | ...                              | `x`     |
| 16   | ...                              | `t`     |

**Returns:**

| Byte | Description                                 | Example       |
| ---- | ------------------------------------------- | ------------- |
| 0    | Length of the message (excluding this byte) | `2`           |
| 1    | Command ID (see commands from ESP)          | `FILE_DELETE` |
| 2    | Result code (see below)                     | `0`           |

**Result codes:**

| Value | FILE_DELETE_RES           | Description                           |
| ----- | ------------------------- | ------------------------------------- |
| 0     | SUCCESS                   | File successfully deleted             |
| 1     | ERROR_WHILE_DELETING_FILE | Error while trying to delete the file |
| 2     | FILE_NOT_FOUND            | File does not exist                   |
| 3     | INVALID_PATH_OR_FILE      | Invalid path/file index / filename    |
| 4     | MALFORMED_MESSAGE         | Malformed message                     |

[Back to command list](#Commands-overview)

---

### FILE_SET_CUR

This command sets the position of the working file cursor.  
If the file is smaller than the passed offset, it'll be filled with 0x00.

| Byte    | Description                                 | Example        |
| ------- | ------------------------------------------- | -------------- |
| 0       | Length of the message (excluding this byte) | `2` to `5`     |
| 1       | Command ID (see commands to ESP)            | `FILE_SET_CUR` |
| 2       | Offset low byte                             | `0x00`         |
| 3 (opt) | Offset                                      | `0x00`         |
| 4 (opt) | Offset                                      | `0x10`         |
| 5 (opt) | Offset high byte                            | `0x00`         |

[Back to command list](#Commands-overview)

---

### FILE_READ

This command reads and sends data from the working file.  
You have to pass the number of bytes you want to read.  
If there is no working file currently open, number of bytes will be 0.

| Byte | Description                                 | Example     |
| ---- | ------------------------------------------- | ----------- |
| 0    | Length of the message (excluding this byte) | `2`         |
| 1    | Command ID (see commands to ESP)            | `FILE_READ` |
| 2    | Number of bytes to read (min: 1, max: 253)  | `64`        |

**Returns:**

| Byte | Description                                 | Example     |
| ---- | ------------------------------------------- | ----------- |
| 0    | Length of the message (excluding this byte) | `5`         |
| 1    | Command ID (see commands from ESP)          | `FILE_DATA` |
| 2    | Number of bytes returned                    | `3`         |
| 3    | Data                                        | `0x12`      |
| 4    | Data                                        | `0xDA`      |
| 5    | Data                                        | `0x4C`      |

**Note:** number of bytes returned can be less than the number of bytes requested depending on the file size and the file cursor position.

[Back to command list](#Commands-overview)

---

### FILE_WRITE

This command writes data to the working file.  
If there is no working file currently open, nothing will happen, but nothing is returned.

| Byte | Description                                 | Example      |
| ---- | ------------------------------------------- | ------------ |
| 0    | Length of the message (excluding this byte) | `66`         |
| 1    | Command ID (see commands to ESP)            | `FILE_WRITE` |
| 2    | Data                                        | `0x5F`       |
| ...  | Data                                        | `...`        |
| 66   | Data                                        | `0xAF`       |

[Back to command list](#Commands-overview)

---

### FILE_APPEND

This command appends data to the working file.  
The current cursor position is not affected.  
If there is no working file currently open, nothing will happen, but nothing is returned.

| Byte | Description                                 | Example       |
| ---- | ------------------------------------------- | ------------- |
| 0    | Length of the message (excluding this byte) | `66`          |
| 1    | Command ID (see commands to ESP)            | `FILE_APPEND` |
| 2    | Data                                        | `0x5F`        |
| ...  | Data                                        | `...`         |
| 66   | Data                                        | `0xAF`        |

[Back to command list](#Commands-overview)

---

### FILE_COUNT

This command sends the number of files in a specific path.  
It can be used in auto mode (using predefined path index and filename index) or in manual mode (using path/filename string).

Message first bytes:

| Byte | Description                                 | Example                          |
| ---- | ------------------------------------------- | -------------------------------- |
| 0    | Length of the message (excluding this byte) | `3` (auto), `4` or more (manual) |
| 1    | Command ID (see commands to ESP)            | `FILE_COUNT`                     |
| 2    | Config (see [FILE_CONFIG](#File-config))    | `%zzzzzzdm`                      |

Using **auto mode**:

| Byte | Description                                | Example            |
| ---- | ------------------------------------------ | ------------------ |
| 3    | Path index (see [FILE_PATHS](#File-paths)) | `FILE_PATHS::SAVE` |

Using **manual mode**:

| Byte | Description        | Example |
| ---- | ------------------ | ------- |
| 3    | Path string length | `4`     |
| 4    | Path string        | `/`     |
| 5    | Path string        | `d`     |
| 6    | Path string        | `i`     |
| 7    | Path string        | `r`     |

[Back to command list](#Commands-overview)

**Returns:**

| Byte | Description                                 | Example      |
| ---- | ------------------------------------------- | ------------ |
| 0    | Length of the message (excluding this byte) | `2`          |
| 1    | Command ID (see commands from ESP)          | `FILE_COUNT` |
| 2    | Number of files                             | `3`          |

---

### FILE_GET_LIST

Get list of existing files in a specific path.  
It can be used in auto mode (using predefined path index) or in manual mode (using path string).

Message first bytes:

| Byte | Description                                 | Example         |
| ---- | ------------------------------------------- | --------------- |
| 0    | Length of the message (excluding this byte) | `3` or more     |
| 1    | Command ID (see commands to ESP)            | `FILE_GET_LIST` |
| 2    | Config (see [FILE_CONFIG](#File-config))    | `%zzzzzzdm`     |

Using **auto mode**:

| Byte | Description                                                          | Example            |
| ---- | -------------------------------------------------------------------- | ------------------ |
| 3    | Path index (see [FILE_PATHS](#File-paths))                           | `FILE_PATHS::SAVE` |
|      | _**next bytes are required if you want to use a pagination system**_ |                    |
| 4    | Page size (number of files per page)                                 | `9`                |
| 5    | Current page (0 indexed)                                             | `1`                |

Using **manual mode**:

| Byte | Description                                                          | Example |
| ---- | -------------------------------------------------------------------- | ------- |
| 3    | Item type(s) to return (0: files / 1: paths / 2: both)               | `2`     |
| 4    | Path string length                                                   | `4`     |
| 5    | Path string                                                          | `/`     |
| 6    | Path string                                                          | `d`     |
| 7    | Path string                                                          | `i`     |
| 8    | Path string                                                          | `r`     |
|      | _**next bytes are required if you want to use a pagination system**_ |         |
| 9    | Page size (number of files per page)                                 | `9`     |
| 10   | Current page (0 indexed)                                             | `1`     |

**Notes:**

- _path string_ must be absolute; a trailing `/` is invalid except for the root path `/`.
- _page size_ is capped to 64 in auto mode and 12 in manual mode.

**Returns:**

Message first bytes:

| Byte | Description                                      | Example     |
| ---- | ------------------------------------------------ | ----------- |
| 0    | Length of the message (excluding this byte)      | `2` or more |
| 1    | Command ID (see commands from ESP)               | `FILE_LIST` |
| 2    | Number of files                                  | `3`         |
|      | _**next bytes are returned if files are found**_ |             |

Using **auto mode**:

| Byte | Description | Example |
| ---- | ----------- | ------- |
| 3    | File index  | `1`     |
| 4    | File index  | `5`     |
| 5    | File index  | `10`    |

Using **manual mode**:

| Byte | Description        | Example |
| ---- | ------------------ | ------- |
| 3    | Item string length | `9`     |
| 4    | Item string        | `f`     |
| 5    | ...                | `i`     |
| 6    | ...                | `l`     |
| 7    | ...                | `e`     |
| 8    | ...                | `1`     |
| 9    | ...                | `.`     |
| 10   | ...                | `e`     |
| 11   | ...                | `x`     |
| 12   | ...                | `t`     |
| 13   | Item string length | `7`     |
| 14   | Item string        | `s`     |
| 15   | ...                | `u`     |
| 16   | ...                | `b`     |
| 17   | ...                | `p`     |
| 18   | ...                | `a`     |
| 19   | ...                | `t`     |
| 20   | ...                | `h`     |

**Notes:**

- If bit 7 of the item string length is set, then it's a folder.
- The maximum number of returned items is 64 in auto mode and 12 in manual mode.

[Back to command list](#Commands-overview)

---

### FILE_GET_FREE_ID

Get first free file ID in a specific predefined path.  
If the destination is greater than 1, then 0 (ESP Flash) will be used.

| Byte | Description                                 | Example            |
| ---- | ------------------------------------------- | ------------------ |
| 0    | Length of the message (excluding this byte) | `3`                |
| 1    | Command ID (see commands to ESP)            | `FILE_GET_FREE_ID` |
| 2    | Desination (0: ESP Flash / 1: SD card)      | `0`                |
| 3    | Path index (see [FILE_PATHS](#File-paths))  | `FILE_PATHS::SAVE` |

**Returns:**

| Byte | Description                                            | Example    |
| ---- | ------------------------------------------------------ | ---------- |
| 0    | Length of the message (excluding this byte)            | `1` or `2` |
| 1    | Command ID (see commands from ESP)                     | `FILE_ID`  |
|      | _**next byte is returned if a free file ID is found**_ |            |
| 2    | File ID                                                | `3`        |

[Back to command list](#Commands-overview)

---

### FILE_GET_FS_INFO

This command returns file system info.

Message first bytes:

| Byte | Description                                 | Example            |
| ---- | ------------------------------------------- | ------------------ |
| 0    | Length of the message (excluding this byte) | `2`                |
| 1    | Command ID (see commands to ESP)            | `FILE_GET_FS_INFO` |
| 2    | Config (see [FILE_CONFIG](#File-config))    | `%zzzzzzdm`        |

**Returns:**

| Byte | Description                                           | Example        |
| ---- | ----------------------------------------------------- | -------------- |
| 0    | Length of the message (excluding this byte)           | `1` or `27`    |
| 1    | Command ID (see commands from ESP)                    | `FILE_FS_INFO` |
|      | _**next bytes are returned if file system is ready**_ |                |
|      | _**and message is correct**_                          |                |
| 2    | Total space high byte                                 | `0x00`         |
| 3    | Total space                                           | `0x00`         |
| 4    | Total space                                           | `0x00`         |
| 5    | Total space                                           | `0x00`         |
| 6    | Total space                                           | `0x00`         |
| 7    | Total space                                           | `0x1F`         |
| 8    | Total space                                           | `0xA0`         |
| 9    | Total space low byte                                  | `0x00`         |
| 10   | Free space high byte                                  | `0x00`         |
| 11   | Free space                                            | `0x00`         |
| 12   | Free space                                            | `0x00`         |
| 13   | Free space                                            | `0x00`         |
| 14   | Free space                                            | `0x00`         |
| 15   | Free space                                            | `0x1A`         |
| 16   | Free space                                            | `0x40`         |
| 17   | Free space low byte                                   | `0x00`         |
| 18   | Free space percentage (max is 100 - 0x64)             | `0x53`         |
| 19   | Used space high byte                                  | `0x00`         |
| 20   | Used space                                            | `0x00`         |
| 21   | Used space                                            | `0x00`         |
| 22   | Used space                                            | `0x00`         |
| 23   | Used space                                            | `0x00`         |
| 24   | Used space                                            | `0x56`         |
| 25   | Used space                                            | `0x00`         |
| 26   | Used space low byte                                   | `0x00`         |
| 27   | Used space percentage (max is 100 - 0x64)             | `0x10`         |

[Back to command list](#Commands-overview)

---

### FILE_GET_INFO

This command returns file info (size in bytes and crc32).  
It can be used in auto mode (using predefined path index and filename index) or in manual mode (using path/filename string).

Message first bytes:

| Byte | Description                                 | Example         |
| ---- | ------------------------------------------- | --------------- |
| 0    | Length of the message (excluding this byte) | `4` or more     |
| 1    | Command ID (see commands to ESP)            | `FILE_GET_INFO` |
| 2    | Config (see [FILE_CONFIG](#File-config))    | `%zzzzzzdm`     |

Using **auto mode**:

| Byte | Description                                | Example            |
| ---- | ------------------------------------------ | ------------------ |
| 3    | Path index (see [FILE_PATHS](#File-paths)) | `FILE_PATHS::SAVE` |
| 4    | File index (0 to 63)                       | `5`                |

Using **manual mode**:

| Byte | Description                      | Example |
| ---- | -------------------------------- | ------- |
| 3    | File string length (maximum 120) | `13`    |
| 4    | File string                      | `/`     |
| 5    | ...                              | `d`     |
| 6    | ...                              | `i`     |
| 7    | ...                              | `r`     |
| 8    | ...                              | `/`     |
| 9    | ...                              | `f`     |
| 10   | ...                              | `i`     |
| 11   | ...                              | `l`     |
| 12   | ...                              | `e`     |
| 13   | ...                              | `.`     |
| 14   | ...                              | `e`     |
| 15   | ...                              | `x`     |
| 16   | ...                              | `t`     |

**Returns:**

| Byte | Description                                    | Example     |
| ---- | ---------------------------------------------- | ----------- |
| 0    | Length of the message (excluding this byte)    | `1` or `9`  |
| 1    | Command ID (see commands from ESP)             | `FILE_INFO` |
|      | _**next bytes are returned if file is found**_ |             |
| 2    | CRC32 high byte                                | `0x3B`      |
| 3    | CRC32                                          | `0x84`      |
| 4    | CRC32                                          | `0xE6`      |
| 5    | CRC32 low byte                                 | `0xFB`      |
| 6    | Size high byte                                 | `0x00`      |
| 7    | Size                                           | `0x00`      |
| 8    | Size                                           | `0x10`      |
| 9    | Size low byte                                  | `0x00`      |

[Back to command list](#Commands-overview)

---

### FILE_DOWNLOAD

This command downloads a file from a specific URL to a specific path index / file index.  
It can be used in auto mode (using predefined path index and filename index) or in manual mode (using path/filename string).  
If the destination file exists, it'll be deleted.  
The URL **must** use HTTP or HTTPS protocol.

Message first bytes:

| Byte | Description                                 | Example         |
| ---- | ------------------------------------------- | --------------- |
| 0    | Length of the message (excluding this byte) | `27`            |
| 1    | Command ID (see commands to ESP)            | `FILE_DOWNLOAD` |
| 2    | Config (see [FILE_CONFIG](#File-config))    | `%zzzzzzdm`     |
| 3    | URL String length                           | `22`            |
| 4    | URL String (source)                         | `h`             |
| 5    | ...                                         | `t`             |
| 6    | ...                                         | `t`             |
| 7    | ...                                         | `p`             |
| 8    | ...                                         | `:`             |
| 9    | ...                                         | `/`             |
| 10   | ...                                         | `/`             |
| 11   | ...                                         | `u`             |
| 12   | ...                                         | `r`             |
| 13   | ...                                         | `l`             |
| 14   | ...                                         | `.`             |
| 15   | ...                                         | `f`             |
| 16   | ...                                         | `r`             |
| 17   | ...                                         | `/`             |
| 18   | ...                                         | `f`             |
| 19   | ...                                         | `i`             |
| 20   | ...                                         | `l`             |
| 21   | ...                                         | `e`             |
| 22   | ...                                         | `.`             |
| 23   | ...                                         | `t`             |
| 24   | ...                                         | `x`             |
| 25   | ...                                         | `t`             |

Using **auto mode**:

| Byte | Description                                | Example            |
| ---- | ------------------------------------------ | ------------------ |
| 26   | Path index (see [FILE_PATHS](#File-paths)) | `FILE_PATHS::SAVE` |
| 27   | File ID                                    | `3`                |

Using **manual mode**:

| Byte | Description                      | Example |
| ---- | -------------------------------- | ------- |
| 26   | File string length (maximum 120) | `13`    |
| 27   | File string (destination)        | `/`     |
| 28   | ...                              | `d`     |
| 29   | ...                              | `i`     |
| 30   | ...                              | `r`     |
| 31   | ...                              | `/`     |
| 32   | ...                              | `f`     |
| 33   | ...                              | `i`     |
| 34   | ...                              | `l`     |
| 35   | ...                              | `e`     |
| 36   | ...                              | `.`     |
| 37   | ...                              | `e`     |
| 38   | ...                              | `x`     |
| 39   | ...                              | `t`     |

**Returns:**

| Byte | Description                                            | Example         |
| ---- | ------------------------------------------------------ | --------------- |
| 0    | Length of the message (excluding this byte)            | `4`             |
| 1    | Command ID (see commands from ESP)                     | `FILE_DOWNLOAD` |
| 2    | Result code (see below)                                | `0`             |
| 3    | HTTP status high byte                                  | `0x00`          |
| 4    | HTTP status low byte or network error code (see notes) | `0xC8`          |

**Result codes:**

| Value | FILE_DOWNLOAD_RES                    | Description                                         |
| ----- | ------------------------------------ | --------------------------------------------------- |
| 0     | SUCCESS                              | HTTP status is 200, 203 or 204                      |
| 1     | INVALID_DESTINATION                  | Invalid destination (path/filename)                 |
| 2     | ERROR_WHILE_DELETING_FILE            | Error while deleting existing file                  |
| 3     | UNKNOWN_OR_UNSUPPORTED_PROTOCOL      | Unknown or unsupported protocol                     |
| 4     | NETWORK_ERROR                        | Network error (code in byte 4, see below)           |
| 5     | HTTP_STATUS_NOT_OK                   | Error (HTTP status different than 200, 203 and 204) |
| 6     | MALFORMED_MESSAGE                    | Malformed message                                   |
| 7     | ERROR_WHILE_OPENING_DESTINATION_FILE | Error while opening destination file                |
| 8     | FAILED_TO_CONNECT_TO_URL             | Failed to connect to URL                            |
| 9     | TCP_CONNECTION_ACTIVE                | A (secured) TCP connection is already active        |
|       |                                      | (possibly server connection)                        |

**Network error codes:**

| Value | FILE_DOWNLOAD_NETWORK_ERR       | Description                     |
| ----- | ------------------------------- | ------------------------------- |
| -1    | CONNECTION_FAILED               | Connection failed               |
| -2    | SEND_HEADER_FAILED              | Send header failed              |
| -3    | SEND_PAYLOAD_FAILED             | Send payload failed             |
| -4    | NOT_CONNECTED                   | Not connected                   |
| -5    | CONNECTION_LOST                 | Connection lost                 |
| -6    | NO_STREAM                       | No stream                       |
| -7    | NO_HTTP_SERVER                  | No HTTP server                  |
| -8    | NOT_ENOUGH_RAM                  | Not enough RAM                  |
| -9    | TRANSFER_ENCODING_NOT_SUPPORTED | Transfer-Encoding not supported |
| -10   | STREAM_WRITE_ERROR              | Stream write error              |
| -11   | READ_TIMEOUT                    | Read timeout                    |

**Notes:**

- Only HTTP and HTTPS protocols are supported.
- HTTP status in the returned message is valid only if result code is 0 or 5.
- If result code is 5, the body of the message is wrote on destination (as if the code was 0).
- If result code is 4, fourth byte of the returned message contained the network error code.

[Back to command list](#Commands-overview)

---

### FILE_FORMAT

This command formats the file system.  
Current ESP configuration will be saved afterwards.

| Byte | Description                                 | Example       |
| ---- | ------------------------------------------- | ------------- |
| 0    | Length of the message (excluding this byte) | `2`           |
| 1    | Command ID (see commands to ESP)            | `FILE_FORMAT` |
| 2    | Desination (0: ESP Flash / 1: SD card)      | `0`           |

[Back to command list](#Commands-overview)

---

## BootROM

A BootROM is provided directly on the cartridge, embedded in the FPGA flash memory.

The BootROM allows you to perform some low-level operations:

- display cartridge information
- display ESP information
- configure Wi-Fi networks
- configure game server hostname and port
- update the cartridge from a file on the ESP flash memory or SD card
- manage files on the ESP flash memory or SD card
- reset the ESP to factory settings

See the [NES BootROM documentation](NES/bootrom.md) for access instructions, initial Wi-Fi setup, cartridge updates and error codes.

---

## TODO

- [ ] Add math functions/commands (multiplication, division, cos, sin, ...)
