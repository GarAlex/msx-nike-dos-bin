# Nike-DOS

MSX-DOS 1 compatible system for MSX2, with a RAM disk, 80 columns and more commands. By Kim Rado (1987-88) and
Ted Chary (1989). It began as a disassembly of MSX-DOS 1, and `COMMAND.COM` still has much of Microsoft's code.

This repository has only the built files, on the [Releases](https://github.com/GarAlex/msx-nike-dos-bin/releases) page.

| Version | COMMAND | |
|---|---|---|
| [3.49](https://github.com/GarAlex/msx-nike-dos-bin/releases/tag/v3.49) | 1.23 | 2026. Drive `C:` in video memory, also with 64 KB of RAM. Works on a real Sanyo MSX2+ |
| [3.48](https://github.com/GarAlex/msx-nike-dos-bin/releases/tag/v3.48) | 1.22 | 2026. RAM in any slot, fixes. Works on a real Yamaha MSX2 and a Sanyo MSX2+ |
| [3.45](https://github.com/GarAlex/msx-nike-dos-bin/releases/tag/v3.45) | 1.21 | The original. Needs RAM in slot 3-2, as in the Russian Yamaha YIS-503IIIR and YIS-805/128R2 |

### Version by Rst7, with modules

Rst7 made another version from 3.45 in 1991-92. The RAM disk and the hotkeys are modules, named in `CONFIG.SYS`. Each
release is one ZIP with six files and a text file.

| Version | COMMAND | |
|---|---|---|
| [3.62](https://github.com/GarAlex/msx-nike-dos-bin/releases/tag/v3.62) | 1.32 | 2026. Drive `C:` up to 952 KB with a memory mapper, screen restored after `BASIC`. Works on a real Sanyo MSX2+ with 64 KB, 512 KB and 1 MB |
| [3.61](https://github.com/GarAlex/msx-nike-dos-bin/releases/tag/v3.61) | 1.31 | 2026. `HELP` with all the commands, cursor in `NOTE` fixed. Works on a real Sanyo MSX2+ with 64 KB |
| [3.60](https://github.com/GarAlex/msx-nike-dos-bin/releases/tag/v3.60) | 1.30 | 2026. 3.53 with fixes: RAM in any slot, also with 64 KB |
| [3.53](https://github.com/GarAlex/msx-nike-dos-bin/releases/tag/v3.53) | 1.26 | 1992. The original files. Needs RAM in slot 3-2, as in the Russian Yamaha YIS-503IIIR and YIS-805/128R2 |

Its COMMAND also has work by NSG (1990). More commands: `NOTE` (a page for notes in video memory), `BAS`, `RESET`.
`HELP` is in 3.61 and 3.62. `XALT.SYS` turns the screen off after a minute without a key; CTRL+GRAPH+SELECT turns this on or off.

In 3.62 the size of drive `C:` depends on the memory mapper and is chosen at each start:

| Mapper | `DISK` shows | Free on `C:` |
|---|---|---|
| none or 64 KB | 0 7 | 109 KB, in video memory |
| 128 KB | 4 7 | 168 KB, also in video memory |
| 256 KB | 12 0 | 188 KB |
| 512 KB | 28 0 | 444 KB |
| 1 MB and more | 60 0 | 952 KB |

`DISK n k` changes it and erases `C:`: n blocks of 16 KB in RAM, k in video memory. Programs that use the mapper themselves,
like Double Computer, can overwrite the files.

The rest of this page is about 3.45 to 3.49.

## Install

Copy `MSXDOS.SYS` and `COMMAND.COM` of the same version to a bootable MSX-DOS 1 diskette, in place of the files there.
Use a spare diskette, and keep your old one.

## RAM disk

On a machine with one floppy drive and at least 128 KB of RAM, drive `C:` is in the last 64 KB of the memory mapper.
`DISK 4 7` adds video memory, 172032 bytes in all, and erases what was on `C:`.

With 64 KB of RAM there is no drive `C:` at the start. `DISK 0 7` makes one of 112 KB in video memory (3.49). The command
can be in `AUTOEXEC.BAT`. Programs that use the graphics screens can overwrite files in video memory, and a program that
starts DOS again leaves `C:` empty.

With a 128 KB mapper, do not use it together with [Double Computer](https://github.com/GarAlex/msx-double-computer): both
use the same memory. The large RAM disk with video memory conflicts with it on any machine.

## Commands

Besides the usual ones of MSX-DOS 1 (`DIR`, `COPY`, `TYPE`, `REN`, `DEL`, `DATE`, `TIME`, `MODE`, `FORMAT`, `BASIC` ...):

| Command | |
|---|---|
| `HELP` | List of commands |
| `COPY /F`, `DEL /F` | Do not ask about each file when the name has `*` or `?` |
| `PRINT file` | Print a file |
| `FREE [drive:]` | Free and used space |
| `CLS`, `COLOR n k` | Clear the screen, set colors |
| `KEY ON`, `KEY OFF`, `KEY n text` | Function keys |
| `DISK n k` | Size of the RAM disk: n from 0 to 4 for RAM, k from 0 to 7 for video memory |
| `BOOT drive:` | Drive to load `COMMAND.COM` from |
| `SAVE`, `LOAD` | Keep function keys, colors and the `BOOT` drive in the boot sector of the diskette, and read them back |
| `SET A`, `SET B` | 80 or 40 columns |
| `SET C`, `SET D` | High speed (at the start), or normal interrupts as in MSX-DOS |
| `SET E` | Reset the printer character table |

If a program hangs, or its music or timer does not work, try `SET D` before it.

## Changes in 3.49

- `DISK 0 k` makes drive `C:` in video memory only, k x 16 KB. It works with 64 KB of RAM too.
- `DISK` shows the size after a change.

## Changes in 3.48

- The RAM can be in any slot.
- No RAM disk when there is no spare memory for it (64 KB of RAM).
- Programs that wait for an interrupt with `HALT` work at high speed.
- `CONOUT` in the BIOS jump table returns with interrupts on, as in MSX-DOS.
- `SAVE` writes nothing if the boot sector could not be read. `HELP` explains the letters of `SET`.
