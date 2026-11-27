# Rainbow file system image format

Rainbow file system images conventionally use the `.fs` filename extension:

- `.esp.fs` for the ESP flash content
- `.sd.fs` for the SD card content

An image consists of the following sections, in order:

- one 9-byte image header
- zero or more file or folder entries
- one 1-byte end marker

Writers must not append data after the end marker.

## Image header

The 9-byte image header has the following format:

- bytes 0-6: constant `$52 $4E $42 $57 $46 $53 $1A` (`RNBWFS` followed by the MS-DOS end-of-file byte)
- byte 7: image format version, only version 0 is currently supported
- byte 8: target (0: ESP flash, 1: SD card)

## Entries

Each entry begins with a two-byte marker identifying its type. Entries may appear in any order before the end marker.

Internal paths are stored in each entry rather than in separate directory tables. A file path implicitly defines all its parent folders. Explicit folder entries are therefore only required to preserve empty folders, but a folder entry may also have child entries.

### File entry

A file entry consists of:

- a 2-byte file marker
- a 4-byte file-data length
- a length-prefixed internal path
- the raw file data

The file entry format is:

- bytes 0-1: constant `$46 $3E` (`F>`)
- bytes 2-5: unsigned 32-bit file-data length in big-endian order, most significant byte first
- byte 6: internal path length in bytes
- bytes 7-?: internal path
- following bytes: exactly the declared number of raw file-data bytes

Zero-length files are valid and contain no data bytes after their path. The maximum file-data length is 2,147,483,647 bytes.

### Folder entry

A folder entry consists of:

- a 2-byte folder marker
- a length-prefixed internal path

The folder entry format is:

- bytes 0-1: constant `$44 $3E` (`D>`)
- byte 2: internal path length in bytes
- bytes 3-?: internal path

Folder entries do not contain a data-length field or file data.

## Internal paths

Every internal path:

- must begin with `/`
- must use `/` as its separator
- must not end with `/`
- must not contain empty components
- must contain one or more path components
- must fit in the one-byte path-length field
- is limited to 120 bytes, including the initial slash and separators
- has no separate depth limit

Each path component:

- is 1 to 19 bytes, including any extension
- contains ASCII characters only
- may contain only ASCII letters, digits, `_`, `-` and `.`
- must not be `.` or `..`
- must not end with `.`

Extensions are optional and have no separate length limit.

Name case is preserved. File names are case-sensitive on the ESP flash and case-insensitive on the SD card. An image must not contain entries that resolve to the same location on the target file system, and a file must not be used as a parent directory.

Examples of valid paths:

```text
/config.bin
/levels/world1/map.bin
/gfx/tiles.chr
```

## End marker

The entry sequence ends with one byte containing `$FF`.

The end marker is mandatory, including for an empty image. An empty image is therefore exactly 10 bytes long: the 9-byte header followed by $FF.

## Validation

Readers must reject an image when:

- the signature is invalid
- the version is unsupported
- an entry marker is unknown
- an entry or its data is truncated
- an internal path or one of its components violates the path and name rules above
- two entries conflict at the same internal location
- a file is used as a parent path
- the final `$FF` marker is missing
- data is present after the final `$FF` marker
