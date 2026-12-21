# Board results

RC2014 Z80, CP/M-IDE SIO PATA, CP/M 2.2, console 115200 8N2. The collection was mounted with `cpm /col`. A result below is taken from the serial transcript. Harness `FAIL` lines that matched an old line in the scrollback are not repeated here.

`works` means the program loaded, did the action in the last column, and returned to the CCP. `usage` means it printed its help or error text and returned. `not run` means it was left alone on purpose.

## A: file tools

| Program | Result | Console |
| --- | --- | --- |
| STAT | works | `STAT DUMP.COM`: 4 records, 7732k left on A: |
| DUMP | works | Hex dump of `DUMP.COM`, back at `A>` |
| LS | works | 35 files, 7732K free |
| SD | works | Directory including `DUMP.COM`, 35 files |
| SURVEY | works | 12 ports active |
| XMODEM | usage | Options `/R` `/S` `/C`, stopped at `--More--`. No transfer |
| USQ 1.20 | works | `DUMP.COM is not a squeezed file` |
| LBREXT | usage | Uncompress and overwrite options |
| LOAD | works | No file: returned at once. `LOAD HI` on B: wrote 1 record, last address `010F` |
| MLOAD 2.5 | usage | Input-file and bias text |
| LPUT 2.2 | usage | Empty-library text |
| LU | works | Help, highest memory `58DB` |
| NULU 1.52 | works | Help, Ctrl-C back to `A>` |
| UNCR | usage | Quiet, confirm, and overwrite options |
| UNARC | works | Copyright 1986, 1987 Robert A. Freed |
| CRUNCH, UNCRUNCH | fails | `ZCPR3 required` |
| SUBMIT | usage | `No 'SUB' File Present` |
| CAL | works | No arguments returned at once. `CAL JAN 1982` printed the month |
| DD | works | 35 files, 7732K free |
| DDIR | works | Byte totals, back at `A>` |
| HEXD | works | Dumped a file. The `Later CP/M` string in the binary was not printed |
| LUA | loads | Returned to `A>` with no message |
| SHSAVE | loads | Returned to `A>` with no message. MicroShell was not loaded |
| PIP | works | `PIP TDUMP.COM=DUMP.COM`, then STAT showed the copy |
| ERA | works | Removed `TDUMP.*` and `TEDIT.TXT` |
| ED | works | `ED TEDIT.TXT` printed `NEW FILE` and `E` returned |
| KERMIT-80 4.11 | works | Generic CP/M-80 banner, `EXIT` to `A>` |
| NSWP 2.07 | loads | Signed on, 36 files. `Q` is squeeze, not quit. The session did not get back to `A>` |
| XSUB | not run | Stays resident |

## B: assemblers and debuggers

| Program | Result | Console |
| --- | --- | --- |
| ASM 2.0 | works | `HI.ASM` assembled, `END OF ASSEMBLY` |
| LOAD | works | `HI.COM` printed `ASM-OK` |
| DDT 1.4 | works | `D100,10F` showed `COPYRIGHT`, `G0` to `B>` |
| ZSID 1.5 | works | Same dump, `#G0` to `B>` |
| L80 3.55 | works | Link-80 banner, `*` prompt, Ctrl-C |
| LIB-80 | works | `*` prompt, Ctrl-C |
| M80 | loads | `*` prompt, Ctrl-C. The banner text was not captured |
| MAC, RMAC | usage | `NO SOURCE FILE PRESENT` |
| LIB | usage | `SYNTAX ERROR` |
| LINK | usage | `?` |
| Z80ASM | loads | `%` prompt, Ctrl-C |
| ZTRAN | usage | `8080 to Z80 code Translator`, source file not found |
| MAKESYM | usage | Offset and `/U` text |
| CREF80 | loads | `*` prompt |
| XREF | usage | `no SYM file` |
| LNKFIG | usage | Asked for a legitimate SLRNK or SLRIB file |
| S8 (SLRMAC 1.32) | works | Banner Rel. 1.32, `%` prompt, Ctrl-C |
| SLRIB 1.30 | works | SuperLibrarian banner, `%`, Ctrl-C |
| SLRMAC | loads | `%` prompt, no banner captured |
| SLRNK and SLRNK1 1.31 | works | SuperLinker banner, `%`, Ctrl-C |
| SLRNK+ 2.02 | works | Banner, `%`, Ctrl-C |
| SLRZ80+, Z80ASM+ | loads | Returned to `B>` with no banner. Z3ENV header |
| CONFIG, CONFIGP | usage | Asked for a legitimate filename. Did not patch a file |
| ED80INST | loads | Returned to `B>` with no banner |
| DSDANSI, DSDZANSI | works | `DSD80 by Soft Advances`, then a dump, back at `B>` |
| ZEXDOC | stopped | Six instruction cases printed `OK`. Not finished. Do not resume |
| ZEXALL | not run | |

## C: Hi-Tech C 3.09-21

| Program | Result | Console |
| --- | --- | --- |
| C (driver) | works | Compiled `HI.C` (`printf("HI")`) and linked `HI.COM`, 115 records. Running it printed `HI` |
| N-BODY.C | works | Compiled and linked with `-LF`, 145 records. The program was not executed |
| CREF | works | `cref>` prompt, Ctrl-C |
| DEHUFF | usage | `dehuff -x` text |
| LIBR | works | `libr>` prompt, Ctrl-C |
| OBJTOHEX | usage | `Cannot open l.obj` |
| SYMTOAS V1.00 | usage | `Missing sym file` |
| DEBUG | not run | |

A C source typed through ED is stored in upper case with CR/LF. This CPP reports `undefined control` for that file. `N-BODY.C` on the disk is LF-only and compiles. `-LF` belongs only at the end of the `C` command.

## D: BDS C 1.60

| Program | Result | Console |
| --- | --- | --- |
| CC, CC2, CLINK | works | Compiler v1.60, both parts. Linked program printed `OK` |
| CCONFIG | not run | Saves a terminal setup |

## E: BASIC

| Program | Result | Console |
| --- | --- | --- |
| MBASIC 5.21 | works | 36408 bytes free. `PRINT 2+2` printed `4`. `SYSTEM` to `E>`. Also on M: as `E:MBASIC` |
| MBAS85 5.29 | works | Same `PRINT 2+2` result. `SYSTEM` |
| BBC BASIC 5.00 | works | Replaced the 3.00 file on the board. XMODEM stored 148 records. Banner `BBC BASIC (Z80) Version 5.00`. `PRINT 2+2` printed `4`. `*BYE` to `E>`. `WHATSNEW.TXT` stored 22 records. `A:MD5` is not on this disk |
| FORTEST.BBC | works | 30 records. `CHAIN "FORTEST"` printed `Running FOR...NEXT tests...` and `FOR...NEXT tests completed.` |
| FILETEST.BBC | works | 21 records. `CHAIN "FILETEST"` printed `Running file tests...` and `File tests completed.` No `Failed!` line |
| INT32TST.BBC | works | 23 records. `CHAIN "INT32TST"` printed `Running 32-bit integer tests...` and `32-bit integer tests completed.` |
| ZBASIC 3.03 | loads | Menu and `ZBasic Ready` seen. `QUIT` returns to `E>`. No `PRINT` was captured. Do not re-enter |
| BRUN 5.30 | works | Copyright banner, back at `E>` |
| SAMPLE | works | `This is an example of BASIC-80` |
| RANTEST | works | Annuity table through year 20, `$40,936.00`, back at `E>` |
| CONVERT | usage | ASCII and BBC BASIC conversion text |
| CRC 6.5 | works | 23 files matched |
| D | works | Disk Directory v1.0, 48 files |
| L80 3.43, LIB80, CREF, CREF80 | works | `*` prompt, Ctrl-C |
| M80 | loads | Started and returned. No `*` captured |
| BASCOM | loads | No file, no sign-on, back at `E>` |

`MBASIC` and `MBAS85` are only on E:.

## F: COBOL-80 4.65

| Program | Result | Console |
| --- | --- | --- |
| COBOL | works | `NEWSQ,TTY:=SQUARO` compiled `SQUARO.COB` to `NEWSQ.REL`. `No Errors or Warnings` |
| L80 3.55 | fails | `L80 NEWSQ,COBLIB/S,NEWSQ/N/E` stopped: `?COBLOC not found`. No `COBLOC` file is on F: |
| SQUARO | works | Run `SQUARO`, not `RUNCOB SQUARO`. Square root of 4 is `2.000000000`. `0 IS EOJ` |
| SEQCVT | usage | `SEQCVT OUTFILE=INFILE` |
| CRTEST | works | Cursor, terminator, edit, alarm, highlight, blank line. `END OF TESTS`. Ctrl-C does not leave the terminator prompt; a non-space key does |
| CVISAM, REBUILD | loads | Asked for a length. Ctrl-C |
| LIB, M80 | works | `*` prompt, Ctrl-C |
| CREF80 | loads | `*` prompt |

## G: Pascal

| Program | Result | Console |
| --- | --- | --- |
| TURBO 3.01A | works | Compiled `HI.PAS` (4 lines, 49 bytes). Run printed `TURBO-OK`. `Q` to `G>`. Menu letters do not take Enter. `W` then the file name |
| DIS8080 5.6.1 | usage | Could not open an `.ERL` |
| LIBMT | usage | `LIBMT <.BLD filename>` |
| LINKMT | usage | Invalid input file name |
| SPPFIX 2.0 | usage | `SPPFIX <load-addr>` |
| MTPLUS 5.6.1 | loads | Pascal/MT+ banner, serial 3024-0000-003657. No source file |
| PAS4 4.1 | usage | Nevada Pascal, source file not found |
| EXEC4 4.1 | usage | `INT file not found` |
| XREF 5.2 | loads | Asked `Input file ?`, Ctrl-C |
| TINST | not run | Saves a terminal setup |

## H: PL/I-80 1.4

| Program | Result | Console |
| --- | --- | --- |
| PLI | works | `DEMO` compiled. `END  COMPILATION`. No errors |
| LINK 1.31 | works | Use factor 50 |
| DEMO | works | `HELLO PHILLIP, WELCOME TO PL/I` |
| OPTIMIST | works | `nothing.` became `Actually, something.` Ctrl-C. Answer `Y` if it asks `STOP PL/I` |
| LIB 1.1 | usage | `SYNTAX ERROR` |
| RMAC 1.1 | usage | `NO SOURCE FILE PRESENT` |
| XREF 1.3 | usage | `no SYM file` |
| TE | not run | The editor that was opened is `I:TE` 1.73 |

Overlays `PLI0`, `PLI1`, and `PLI2` must be on the logged drive.

## I: editors

| Program | Result | Console |
| --- | --- | --- |
| TE 1.73 | loads | Empty buffer, ruler, `ESC = menu`. One ESC opened OPTIONS (`eXit` is `X`). Later ESC bytes went into the buffer. Left from the keyboard |
| PF 1.20 | usage | `pf <file> {-dev ...}` |
| PW 1.20 | loads | Perfect Writer menu appeared and returned to `I>` |
| VEDIT, SW, EDIT, MENU, PRINT, PP | not run | Need a terminal install first |

## J: business

| Program | Result | Console |
| --- | --- | --- |
| SC2 | works | SuperCalc2 1.00, DEC VT-100, serial 000161, CP/M 2.2. Sheet opened at A1. `/Quit` then `Y` returned to `J>` |
| MP 1.06 | works | Microsoft Multiplan sheet `TEMP`. `Quit`, then `Y` at `Enter Y to confirm`, back at `J>` |
| DBASE | works | Date prompt accepts a bare return. `? 2+2` printed `4`. `QUIT` printed `End run dBASE II` and returned to `J>` |
| DATTIM | loads | Asked `(MM/DD/YY)`. Ctrl-C returned to `J>` without setting a date |
| SDI | loads | Conversion menu (SuperCalc, CSV, SuperData). Left without converting |
| INSTALL, DBINSTL, MAINTAIN | not run | Installer and file-revise tools |

## K: Infocom

| Program | Result | Console |
| --- | --- | --- |
| ZORK1 | works | Release 88 / serial 840726, West of House, score 0/350. `QUIT` then `Y` |
| ZORK2 | works | Release 48 / serial 840904, Inside the Barrow, 0/400. `QUIT` then `Y` |
| ZORK3 | works | Release 15 / serial 830331, Endless Stair. The `More` pager ate the first `QUIT`. A second `QUIT` then `Y` returned |
| ENCHANTE | works | Release 10 / serial 830810, Fork, 0/400, rank Charlatan. `QUIT` then `Y`. The status line is inverse video and ends in `>` |

## L: Adventure

| Program | Result | Console |
| --- | --- | --- |
| ADVENTUR | fails | Seed `123`, then `YES`. The opening line is cut off (`end of a road before a small brick`). `LOOK` printed cut-off phrases. `QUIT` scored 27 of 350 in 2 turns and `STOP` returned to `L>`. The message file is not intact |

## M: games and demos

Demos were stopped after `MAND` proved slow. The user ended that run. The other picture and game programs were not started.

| Program | Result | Console |
| --- | --- | --- |
| AES-DEMO | works | Test vector `8e a2 b7 ca 51 67 45 bf ea fc 49 90 4b 49 60 89`. Decrypt matches the plaintext. Back at `M>` |
| HELLOWC, HELLOWN, TEST | works | `Hello World` lines, back at `M>` |
| FLOAT | works | Floated integer values |
| FTEST | works | `float: 12.662200` |
| Z80DAA | works | `Computation finished` |
| ELIZA | fails | Banner and the `HELLO` reply were normal. Later `%s` replies printed program bytes. No `bye` command. Ctrl-C to `M>`. The image is a complete Hi-Tech COM, not a truncated compile |
| SIMPLE | do not run | Infinite `OUT (00),A` at address `05F5`. Reset required |
| FILECOPY, LUTCALC | not run | FatFs programs. They write the disk themselves |
| MAND | stopped | Picture was still drawing. The user stopped it |
| MANDEL, MANDEL80, MANDLUT, MANDTAB | not run | Same slow picture |
| CATCHUM, LADDER, LADCONF, ITDARK80, STAR32, STAR32F, STARTREK, UMCHESS, PASSTTY, PASSWORD | not run | Games and prompts. `LADCONF` is a terminal installer |

## N: FORTRAN-80 3.44

| Program | Result | Console |
| --- | --- | --- |
| F80 | works | `F80 PI` is a command error. Interactive `PI,TTY:=PI` compiled. Unit 477 bytes, data 261 bytes, `DSQRT` referenced. A blank line does not leave this `F80`. Ctrl-C does |
| L80 3.44 | works | Linked `PI.REL` with `FORLIB` |
| PI | works | Bounds for N=3 through N=20, then `STOP` |
| CREF80, LIB, M80 | works | `*` prompt, Ctrl-C |

## O: Modula-2, Forth, ALGOL-M, CBASIC

| Program | Result | Console |
| --- | --- | --- |
| FORTH (DX-Forth 4.44) | works | Enter prints `ok`. `1 1 + .` printed `2`. `BYE` to `O>` |
| M2 1.30 | works | `M2 HITHERE` says `no source`. `M2 HITHERE.MOD` compiles. `HITHERE` printed `Hi There` |
| MEMCHECK | works | `huge amounts of memory` |
| ALGOLM 1.1 | works | `ALGOLM HANOI`: 0 errors, wrote `HANOI.AIN`. No file name prints `NG` |
| RUNALG | works | 3 rings, then `NO`, printed seven moves. No file prints `WARNING DI` / `ERROR DW` |
| CBASIC 2.8 | works | `CBASIC HI` compiled a two-line program. `NO ERRORS DETECTED`. Code size 15 |
| CRUN 2.8 | works | Version 2.8 printed `CBASIC-OK` and returned to `O>` |
| CBASXREF | usage | `NO SOURCE FILE: .BAS` when run with no file |
| UNLOAD 2.0 | usage | `NO SOURCE FILE` |
| FORTHF, DX | not run | Same DX-Forth banner is in the file. `FORTH.COM` is the one that ran |
| INSTALL, SETTERM | not run | Terminal installers |
| MD, ME, ML, MLU, LIMA, SETSEARC, MEDUMB | not run | |

## P: Aztec C 1.06B

| Program | Result | Console |
| --- | --- | --- |
| CC | usage | `C Vers. 1.06B 8080`, `No input!` |
| CZ | usage | `C Vers. 1.06B Z80`, `No input!` |
| AS | usage | `No input file given!` |
| LN | usage | `C Linker Vers. 1.06B`, `No input given!` |
| ARCV | usage | `arcv input [destination dir]` |
| R | usage | `usage: r progname args ...` |
| LIBUTIL | usage | `libutil [-artvx]` |

No Aztec program was compiled. Console input through ED and PIP is upper case, and this compiler was not given a lower-case source file.
