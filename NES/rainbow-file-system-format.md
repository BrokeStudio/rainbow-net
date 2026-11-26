# Rainbow file system image format

Rainbow file system images conventionally use the `.fs` filename extension:

- `.esp.fs` for the ESP flash content
- `.sd.fs` for the SD card content

An image consists of the following sections, in order:

- one 8-byte image header
- zero or more file or empty-folder entries
- one 1-byte end marker

Writers must not append data after the end marker.

## Image header

The 8-byte image header has the following format:

- bytes 0-6: constant `$52 $4E $42 $57 $46 $53 $1A` (`RNBWFS` followed by the MS-DOS end-of-file byte)
- byte 7: image format version, only version 0 is currently supported

## Entries

Each entry begins with a two-byte marker identifying its type. Entries may appear in any order before the end marker.

Internal paths are stored in each entry rather than in separate directory tables. A file path implicitly defines all its parent folders. Explicit folder entries are therefore only required to preserve empty folders.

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

Zero-length files are valid and contain no data bytes after their path.

### Empty-folder entry

An empty-folder entry consists of:

- a 2-byte folder marker
- a length-prefixed internal path

The empty-folder entry format is:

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
- is limited to 247 bytes
- must use the 8.3 format for every component

Each 8.3 path component contains:

- a base name from 1 through 8 characters
- optionally, one `.` followed by an extension from 1 through 3 characters

Valid name characters are ASCII letters, digits and:

```text
$ % ' - _ @ ~ ` ! ( ) { } ^ # &
```

Entry names are compared without ASCII case sensitivity. An image must not contain two entries with equivalent names below the same parent, and a file must not be used as a parent folder.

Examples of valid paths:

```text
/config.bin
/levels/world1/map.bin
/gfx/tiles.chr
```

## End marker

The entry sequence ends with one byte containing `$FF`.

The end marker is mandatory, including for an empty image. An empty image is therefore exactly 9 bytes long: the 8-byte header followed by $FF.

## Validation

Readers must reject an image when:

- the signature is invalid
- the version is unsupported
- an entry marker is unknown
- an entry or its data is truncated
- an internal path is empty, malformed, too long or not in 8.3 format
- two entries conflict at the same internal location
- a file is used as a parent path
- the final `$FF` marker is missing
