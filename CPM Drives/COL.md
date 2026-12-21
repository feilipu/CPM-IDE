# COL.zip contents

Directories A: through P: for the Z80 CP/M 2.2 ROM. Copy them under one parent and mount that parent with `cpm /col`.

A `*` in the Board column means that program was started on the RC2014 SIO PATA board. A star is not a pass. The console result is in `BOARD.md`.

781 files, 220 COM programs, 162 started on the board.

| Drive | Files | Bytes | COM | Started |
| --- | ---: | ---: | ---: | ---: |
| A | 34 | 219008 | 30 | 28 |
| B | 45 | 600704 | 31 | 30 |
| C | 62 | 1567662 | 17 | 12 |
| D | 20 | 176768 | 5 | 3 |
| E | 51 | 420493 | 16 | 16 |
| F | 42 | 367872 | 11 | 11 |
| G | 118 | 886784 | 10 | 9 |
| H | 68 | 448640 | 7 | 6 |
| I | 95 | 1289856 | 18 | 3 |
| J | 40 | 477824 | 9 | 6 |
| K | 9 | 401536 | 4 | 4 |
| L | 10 | 184074 | 1 | 1 |
| M | 47 | 538809 | 26 | 10 |
| N | 20 | 147072 | 6 | 6 |
| O | 97 | 1586338 | 22 | 10 |
| P | 23 | 235203 | 7 | 7 |

## A:

File tools, archivers, Kermit, and XMODEM. `SH.COM` and `XSUB.COM` were not started.

34 files, 219008 bytes. 28 of 30 COM programs were started.

| File | Board | Bytes | From |
| --- | :---: | ---: | --- |
| `CAL.COM` | * | 14592 | SYS:CAL.COM |
| `CRUNCH.COM` | * | 5632 | NZCOM:CRUNCH.COM |
| `DD.COM` | * | 1792 | SYS:DD.COM |
| `DDIR.COM` | * | 7552 | SYS:DDIR.COM |
| `DUMP.COM` | * | 512 | SYS:DUMP.COM |
| `ED.COM` | * | 6656 | SYS:ED.COM |
| `ERASE.SUB` |  | 256 | SYS:ERASE.SUB |
| `FULLPRMP.SUB` |  | 128 | SYS:FULLPRMP.SUB |
| `HEXD.COM` | * | 13952 | SYS:HEXD.COM |
| `KERMIT.COM` | * | 29440 | SYS:KERMIT.COM |
| `LBREXT.COM` | * | 8192 | NZCOM:LBREXT.COM |
| `LOAD.COM` | * | 1792 | SYS:LOAD.COM |
| `LPUT.COM` | * | 6144 | NZCOM:LPUT.COM |
| `LS.COM` | * | 4608 | SYS:LS.COM |
| `LU.COM` | * | 20224 | SYS:LU.COM |
| `LUA.COM` | * | 128 | SYS:LUA.COM |
| `MLOAD.COM` | * | 2816 | SYS:MLOAD.COM |
| `NORMPRMP.SUB` |  | 128 | SYS:NORMPRMP.SUB |
| `NSWP.COM` | * | 11776 | SYS:NSWP.COM |
| `NULU.COM` | * | 15616 | HITECHC:NULU.COM |
| `PIP.COM` | * | 7424 | SYS:PIP.COM |
| `SD.COM` | * | 5248 | SYS:SD.COM |
| `SH.COM` |  | 9728 | SYS:SH.COM |
| `SH.OVR` |  | 9984 | SYS:SH.OVR |
| `SHSAVE.COM` | * | 1024 | SYS:SHSAVE.COM |
| `STAT.COM` | * | 5248 | SYS:STAT.COM |
| `SUBMIT.COM` | * | 1280 | SYS:SUBMIT.COM |
| `SURVEY.COM` | * | 1152 | SYS:SURVEY.COM |
| `UNARC.COM` | * | 4736 | SYS:UNARC.COM |
| `UNCR.COM` | * | 6400 | SYS:UNCR.COM |
| `UNCRUNCH.COM` | * | 8064 | NZCOM:UNCRUNCH.COM |
| `USQ.COM` | * | 1920 | SYS:USQ.COM |
| `XMODEM.COM` | * | 4096 | SYS:XMODEM.COM |
| `XSUB.COM` |  | 768 | SYS:XSUB.COM |

## B:

Assemblers, linkers, DDT, ZSID, and DSD-80. `ZEXALL.COM` was not started. `ZEXDOC.COM` was stopped after six OK lines.

45 files, 600704 bytes. 30 of 31 COM programs were started.

| File | Board | Bytes | From |
| --- | :---: | ---: | --- |
| `ASM.COM` | * | 8192 | SYS:ASM.COM |
| `CONFIG.COM` | * | 3968 | SLRTOOL+:CONFIG.COM |
| `CONFIGP.COM` | * | 5632 | SLRTOOL+:CONFIGP.COM |
| `CREF80.COM` | * | 3840 | MSCOBOL:CREF80.COM |
| `DDT.COM` | * | 4864 | SYS:DDT.COM |
| `DSD.HLP` |  | 15360 | DSD-80 |
| `DSDANSI.COM` | * | 15232 | DSD-80 |
| `DSDZANSI.COM` | * | 15744 | DSD-80 |
| `ED80INST.COM` | * | 18944 | SLRTOOL+:ED80INST.COM |
| `ED80INST.REL` |  | 21760 | SLRTOOL+:ED80INST.REL |
| `ED80INST.Z80` |  | 111872 | SLRTOOL+:ED80INST.Z80 |
| `L80.COM` | * | 17280 | MSCOBOL:L80.COM |
| `LIB.COM` | * | 7168 | PLI:LIB.COM |
| `LIB80.COM` | * | 4736 | MSBASCOM:LIB80.COM |
| `LINK.COM` | * | 15744 | PLI:LINK.COM |
| `LNKFIG.COM` | * | 1792 | SLRTOOL+:LNKFIG.COM |
| `M80.COM` | * | 19200 | MSCOBOL:M80.COM |
| `MAC.COM` | * | 16384 | SYS:MAC.COM |
| `MAKESYM.COM` | * | 1152 | SLRTOOL+:MAKESYM.COM |
| `MAKESYM.DOC` |  | 1920 | SLRTOOL+:MAKESYM.DOC |
| `README.LNK` |  | 2432 | SLRTOOL+:README.LNK |
| `RMAC.COM` | * | 13568 | PLI:RMAC.COM |
| `S8.COM` | * | 25216 | SLRTOOL+:S8.COM |
| `SLR.IRV` |  | 1664 | SLRTOOL+:SLR.IRV |
| `SLRIB.COM` | * | 3968 | SLRTOOL+:SLRIB.COM |
| `SLRMAC.COM` | * | 25216 | SLRTOOL+:SLRMAC.COM |
| `SLRNK.COM` | * | 8704 | SLRTOOL+:SLRNK.COM |
| `SLRNK1.COM` | * | 8704 | SLRTOOL+:SLRNK1.COM |
| `SLRNKFIX.ZEX` |  | 1024 | SLRTOOL+:SLRNKFIX.ZEX |
| `SLRNKP.COM` | * | 20224 | SLRTOOL+:SLRNKP.COM |
| `SLRZ80+.COM` | * | 31744 | SLRTOOL+:SLRZ80+.COM |
| `SYNTAX.HLP` |  | 8064 | SLRTOOL+:SYNTAX.HLP |
| `SYSSLR.REL` |  | 23040 | SLRTOOL+:SYSSLR.REL |
| `VSLR.REL` |  | 1664 | SLRTOOL+:VSLR.REL |
| `XREF.COM` | * | 15488 | PLI:XREF.COM |
| `Z8-NEW.IRV` |  | 384 | SLRTOOL+:Z8-NEW.IRV |
| `Z80.LIB` |  | 6016 | PLI:Z80.LIB |
| `Z80ASM+.COM` | * | 31744 | SLRTOOL+:Z80ASM+.COM |
| `Z80ASM-.MSG` |  | 1408 | SLRTOOL+:Z80ASM-.MSG |
| `Z80ASM.COM` | * | 25088 | SLRTOOL+:Z80ASM.COM |
| `Z80ASM.DOC` |  | 2816 | SLRTOOL+:Z80ASM.DOC |
| `ZEXALL.COM` |  | 8704 | SYS:ZEXALL.COM |
| `ZEXDOC.COM` | * | 8704 | SYS:ZEXDOC.COM |
| `ZSID.COM` | * | 10240 | SYS:ZSID.COM |
| `ZTRAN.COM` | * | 4096 | SYS:ZTRAN.COM |

## C:

Hi-Tech C 3.09-21. The driver that ran is `C309-21.COM`. `DEBUG.COM`, `OPTIM.COM`, `C309.COM`, and `C-ORIG.COM` were not started on their own.

62 files, 1567662 bytes. 12 of 17 COM programs were started.

| File | Board | Bytes | From |
| --- | :---: | ---: | --- |
| `$EXEC.COM` | * | 1152 | HITECHC:$EXEC.COM |
| `AM9511.H` |  | 440 | HITECHC:AM9511.H |
| `ASSERT.H` |  | 640 | HITECHC:ASSERT.H |
| `C-ORIG.COM` |  | 19456 | HITECHC:C-ORIG.COM |
| `C309-21.COM` | * | 26752 | HITECHC:C309-21.COM |
| `C309.COM` |  | 19456 | HITECHC:C309.COM |
| `CGEN.COM` | * | 44288 | HITECHC:CGEN.COM |
| `CONIO.H` |  | 625 | HITECHC:CONIO.H |
| `CPM.H` |  | 7424 | HITECHC:CPM.H |
| `CPM.HUF` |  | 31616 | HITECHC:CPM.HUF |
| `CPP.COM` | * | 25984 | HITECHC:CPP.COM |
| `CREF.COM` | * | 16896 | HITECHC:CREF.COM |
| `CRTCPM.OBJ` |  | 1152 | HITECHC:CRTCPM.OBJ |
| `CTYPE.H` |  | 1246 | HITECHC:CTYPE.H |
| `DEBUG.COM` |  | 13568 | HITECHC:DEBUG.COM |
| `DEHUFF.COM` | * | 12032 | HITECHC:DEHUFF.COM |
| `DRTCPM.OBJ` |  | 384 | HITECHC:DRTCPM.OBJ |
| `ERRNO.H` |  | 185 | HITECHC:ERRNO.H |
| `EXEC.H` |  | 384 | HITECHC:EXEC.H |
| `FLOAT.H` |  | 2126 | HITECHC:FLOAT.H |
| `FLOAT.HUF` |  | 22656 | HITECHC:FLOAT.HUF |
| `GEN.HUF` |  | 26368 | HITECHC:GEN.HUF |
| `HITECH.H` |  | 2176 | HITECHC:HITECH.H |
| `HTC-BIN.LBR` |  | 769280 | HITECHC:HTC-BIN.LBR |
| `HTC-INS.SUB` |  | 1200 | HITECHC:HTC-INS.SUB |
| `HUFF.HUF` |  | 11648 | HITECHC:HUFF.HUF |
| `HUFFORIG.HUF` |  | 10368 | HITECHC:HUFFORIG.HUF |
| `LIB9511.LIB` |  | 5632 | HITECHC:LIB9511.LIB |
| `LIBC.LIB` |  | 109824 | HITECHC:LIBC.LIB |
| `LIBCORIG.LIB` |  | 61056 | HITECHC:LIBCORIG.LIB |
| `LIBF.LIB` |  | 41728 | HITECHC:LIBF.LIB |
| `LIBFORIG.LIB` |  | 25472 | HITECHC:LIBFORIG.LIB |
| `LIBOVR.LIB` |  | 1664 | HITECHC:LIBOVR.LIB |
| `LIBR.COM` | * | 18048 | HITECHC:LIBR.COM |
| `LIMITS.H` |  | 770 | HITECHC:LIMITS.H |
| `LINQ.COM` | * | 30080 | HITECHC:LINQ.COM |
| `LOCALE.H` |  | 695 | HITECHC:LOCALE.H |
| `MATH.H` |  | 512 | HITECHC:MATH.H |
| `N-BODY.C` |  | 4480 | HITECHC:N-BODY.C |
| `NRTCPM.OBJ` |  | 1280 | HITECHC:NRTCPM.OBJ |
| `NULU.COM` |  | 15616 | HITECHC:NULU.COM |
| `OBJTOHEX.COM` | * | 24448 | HITECHC:OBJTOHEX.COM |
| `OPTIM.COM` |  | 28160 | HITECHC:OPTIM.COM |
| `OPTIONS` |  | 1024 | HITECHC:OPTIONS |
| `OVERLAY.H` |  | 128 | HITECHC:OVERLAY.H |
| `P1.COM` | * | 39936 | HITECHC:P1.COM |
| `RRTCPM.OBJ` |  | 1408 | HITECHC:RRTCPM.OBJ |
| `SETJMP.H` |  | 384 | HITECHC:SETJMP.H |
| `SIGNAL.H` |  | 1280 | HITECHC:SIGNAL.H |
| `STAT.H` |  | 768 | HITECHC:STAT.H |
| `STDARG.H` |  | 377 | HITECHC:STDARG.H |
| `STDDEF.H` |  | 390 | HITECHC:STDDEF.H |
| `STDINT.H` |  | 286 | HITECHC:STDINT.H |
| `STDIO.H` |  | 4091 | HITECHC:STDIO.H |
| `STDIO.HUF` |  | 20864 | HITECHC:STDIO.HUF |
| `STDLIB.H` |  | 1562 | HITECHC:STDLIB.H |
| `STRING.H` |  | 1855 | HITECHC:STRING.H |
| `SYMTOAS.COM` | * | 13440 | HITECHC:SYMTOAS.COM |
| `SYS.H` |  | 1009 | HITECHC:SYS.H |
| `TIME.H` |  | 1462 | HITECHC:TIME.H |
| `UNIXIO.H` |  | 799 | HITECHC:UNIXIO.H |
| `ZAS.COM` | * | 37632 | HITECHC:ZAS.COM |

## D:

BDS C 1.60. `CCONFIG.COM` was not started. It saves a terminal setup.

20 files, 176768 bytes. 3 of 5 COM programs were started.

| File | Board | Bytes | From |
| --- | :---: | ---: | --- |
| `BDSCIO.H` |  | 2560 | BDS C 1.60 |
| `BUGS.DOC` |  | 1280 | BDS C 1.60 |
| `C.CCC` |  | 1536 | BDS C 1.60 |
| `C.SUB` |  | 128 | BDS C 1.60 |
| `CC.COM` | * | 15360 | BDS C 1.60 |
| `CC2.COM` | * | 17280 | BDS C 1.60 |
| `CCONFIG.COM` |  | 19968 | BDS C 1.60 |
| `CHARIO.C` |  | 3712 | BDS C 1.60 |
| `CLIB.COM` |  | 5376 | BDS C 1.60 |
| `CLINK.COM` | * | 5504 | BDS C 1.60 |
| `DEFF.CRL` |  | 12288 | BDS C 1.60 |
| `DEFF15.CRL` |  | 9600 | BDS C 1.60 |
| `DEFF2.CRL` |  | 5376 | BDS C 1.60 |
| `FILES.DOC` |  | 2176 | BDS C 1.60 |
| `LIBRARY.C` |  | 46208 | BDS C 1.60 |
| `LIBRARY.CRL` |  | 7296 | BDS C 1.60 |
| `LIBRARY.H` |  | 10752 | BDS C 1.60 |
| `LONG.C` |  | 2560 | BDS C 1.60 |
| `TARGET.C` |  | 3840 | BDS C 1.60 |
| `_READ.ME` |  | 3968 | BDS C 1.60 |

## E:

BASIC-80 5.21, BASCOM, BBC BASIC (Z80) 5.00, BASIC-85 5.29, and ZBASIC 3.03. ZBASIC reached `ZBasic Ready`. No PRINT was captured. `BBCBASIC.COM` is version 5.00 from `BBCZ80V5` `B/0/BBCBASIC.COM`. On the board it printed `Version 5.00`, `PRINT 2+2` printed `4`, and `*BYE` returned to `E>`. The other BBC files are the 3.00 set named in `CRCKLIST.CRC`. `WHATSNEW.TXT` is the v5 feature list. `FORTEST.BBC`, `FILETEST.BBC`, and `INT32TST.BBC` were chained on the board and each printed its completed line. `BBCTUBE.COM` and the RunCPM disk were not copied.

51 files, 420493 bytes. 16 of 16 COM programs were started.

| File | Board | Bytes | From |
| --- | :---: | ---: | --- |
| `ANIMAL.BBC` |  | 3072 | BBCBASIC:ANIMAL.BBC |
| `ANIMAL.DAT` |  | 1280 | BBCBASIC:ANIMAL.DAT |
| `BASCOM.COM` | * | 32384 | MSBASCOM:BASCOM.COM |
| `BASCOM.HLP` |  | 14976 | MSBASCOM:BASCOM.HLP |
| `BASCOM2.HLP` |  | 29312 | MSBASCOM:BASCOM2.HLP |
| `BASLIB.REL` |  | 24960 | MSBASCOM:BASLIB.REL |
| `BBCBASIC.COM` | * | 18944 | BBCZ80V5:B/0/BBCBASIC.COM |
| `BBCBASIC.TXT` |  | 15360 | BBCBASIC:BBCBASIC.TXT |
| `BBCDIST.MAC` |  | 4352 | BBCBASIC:BBCDIST.MAC |
| `BRUN.COM` | * | 15488 | MSBASCOM:BRUN.COM |
| `CONVERT.COM` | * | 2304 | BBCBASIC:CONVERT.COM |
| `CRC.COM` | * | 2688 | BBCBASIC:CRC.COM |
| `CRCKLIST.CRC` |  | 896 | BBCBASIC:CRCKLIST.CRC |
| `CREF.COM` | * | 3968 | MSBASCOM:CREF.COM |
| `CREF80.COM` | * | 3968 | MSBASCOM:CREF80.COM |
| `D.COM` | * | 1792 | MSBASCOM:D.COM |
| `F-INDEX.BBC` |  | 6784 | BBCBASIC:F-INDEX.BBC |
| `F-RAND0.BBC` |  | 1408 | BBCBASIC:F-RAND0.BBC |
| `F-RAND1.BBC` |  | 2304 | BBCBASIC:F-RAND1.BBC |
| `F-RAND2.BBC` |  | 8064 | BBCBASIC:F-RAND2.BBC |
| `F-RSER1.BBC` |  | 384 | BBCBASIC:F-RSER1.BBC |
| `F-RSER2.BBC` |  | 1152 | BBCBASIC:F-RSER2.BBC |
| `F-RSTD.BBC` |  | 1152 | BBCBASIC:F-RSTD.BBC |
| `F-WESER1.BBC` |  | 1024 | BBCBASIC:F-WESER1.BBC |
| `F-WESER2.BBC` |  | 3072 | BBCBASIC:F-WESER2.BBC |
| `F-WSER1.BBC` |  | 640 | BBCBASIC:F-WSER1.BBC |
| `F-WSER2.BBC` |  | 2944 | BBCBASIC:F-WSER2.BBC |
| `F-WSTD.BBC` |  | 2560 | BBCBASIC:F-WSTD.BBC |
| `FILETEST.BBC` | * | 2688 | BBCZ80V5:B/0/FILETEST.BBC |
| `FORTEST.BBC` | * | 3832 | BBCZ80V5:B/0/FORTEST.BBC |
| `INT32TST.BBC` | * | 2944 | BBCZ80V5:B/0/INT32TST.BBC |
| `L80.COM` | * | 10752 | MSBASCOM:L80.COM |
| `LIB80.COM` | * | 4736 | MSBASCOM:LIB80.COM |
| `M80.COM` | * | 20096 | MSBASCOM:M80.COM |
| `MBAS85.COM` | * | 24320 | SYS:MBASIC.COM |
| `MBASIC.COM` | * | 24320 | MSBASCOM:MBASIC.COM |
| `MERGE.BBC` |  | 768 | BBCBASIC:MERGE.BBC |
| `OBSLIB.REL` |  | 48384 | MSBASCOM:OBSLIB.REL |
| `RANTEST.ASC` |  | 640 | MSBASCOM:RANTEST.ASC |
| `RANTEST.BAS` |  | 384 | MSBASCOM:RANTEST.BAS |
| `RANTEST.COM` | * | 1408 | MSBASCOM:RANTEST.COM |
| `RANTEST.REL` |  | 640 | MSBASCOM:RANTEST.REL |
| `READ.ME` |  | 1408 | BBCBASIC:READ.ME |
| `SAMPLE.BAS` |  | 128 | MSBASCOM:SAMPLE.BAS |
| `SAMPLE.COM` | * | 640 | MSBASCOM:SAMPLE.COM |
| `SAMPLE.REL` |  | 256 | MSBASCOM:SAMPLE.REL |
| `SORT.BBC` |  | 1920 | BBCBASIC:SORT.BBC |
| `SORTREAL.BBC` |  | 2048 | BBCBASIC:SORTREAL.BBC |
| `WHATSNEW.TXT` |  | 2709 | BBCZ80V5:B/0/WHATSNEW.TXT |
| `ZBASIC.COM` | * | 24704 | ZBASIC 3.03 |
| `ZBASIC.HLP` |  | 33536 | ZBASIC 3.03 |

## F:

COBOL-80 4.65. `SQUARO.COM` runs. Linking a new COBOL program stops because `COBLOC` is not on this drive.

42 files, 367872 bytes. 11 of 11 COM programs were started.

| File | Board | Bytes | From |
| --- | :---: | ---: | --- |
| `CDADDS.MAC` |  | 4224 | MSCOBOL:CDADDS.MAC |
| `CDADDS.REL` |  | 512 | MSCOBOL:CDADDS.REL |
| `CDADM3.MAC` |  | 4864 | MSCOBOL:CDADM3.MAC |
| `CDADM3.REL` |  | 512 | MSCOBOL:CDADM3.REL |
| `CDANSI.MAC` |  | 4864 | MSCOBOL:CDANSI.MAC |
| `CDANSI.REL` |  | 512 | MSCOBOL:CDANSI.REL |
| `CDBEE.MAC` |  | 4352 | MSCOBOL:CDBEE.MAC |
| `CDBEE.REL` |  | 512 | MSCOBOL:CDBEE.REL |
| `CDHZ15.MAC` |  | 4352 | MSCOBOL:CDHZ15.MAC |
| `CDHZ15.REL` |  | 512 | MSCOBOL:CDHZ15.REL |
| `CDISB.MAC` |  | 3968 | MSCOBOL:CDISB.MAC |
| `CDISB.REL` |  | 512 | MSCOBOL:CDISB.REL |
| `CDPERK.MAC` |  | 3968 | MSCOBOL:CDPERK.MAC |
| `CDPERK.REL` |  | 512 | MSCOBOL:CDPERK.REL |
| `CDSROC.MAC` |  | 3968 | MSCOBOL:CDSROC.MAC |
| `CDSROC.REL` |  | 512 | MSCOBOL:CDSROC.REL |
| `CDWH19.MAC` |  | 4096 | MSCOBOL:CDWH19.MAC |
| `CDWH19.REL` |  | 512 | MSCOBOL:CDWH19.REL |
| `CDZEPH.MAC` |  | 4352 | MSCOBOL:CDZEPH.MAC |
| `CDZEPH.REL` |  | 512 | MSCOBOL:CDZEPH.REL |
| `COBLBX.REL` |  | 27904 | MSCOBOL:COBLBX.REL |
| `COBLIB.REL` |  | 52864 | MSCOBOL:COBLIB.REL |
| `COBOL.COM` | * | 32000 | MSCOBOL:COBOL.COM |
| `COBOL1.OVR` |  | 12416 | MSCOBOL:COBOL1.OVR |
| `COBOL2.OVR` |  | 13056 | MSCOBOL:COBOL2.OVR |
| `COBOL3.OVR` |  | 18176 | MSCOBOL:COBOL3.OVR |
| `COBOL4.OVR` |  | 6400 | MSCOBOL:COBOL4.OVR |
| `CREF80.COM` | * | 3840 | MSCOBOL:CREF80.COM |
| `CRTDRV.REL` |  | 384 | MSCOBOL:CRTDRV.REL |
| `CRTEST.COB` |  | 7040 | MSCOBOL:CRTEST.COB |
| `CRTEST.COM` | * | 6784 | USER:CRTEST.COM |
| `CVISAM.COM` | * | 39168 | MSCOBOL:CVISAM.COM |
| `DEBUG.REL` |  | 5120 | MSCOBOL:DEBUG.REL |
| `L80.COM` | * | 17280 | MSCOBOL:L80.COM |
| `LIB.COM` | * | 4736 | MSCOBOL:LIB.COM |
| `M80.COM` | * | 19200 | MSCOBOL:M80.COM |
| `REBUILD.COM` | * | 19456 | MSCOBOL:REBUILD.COM |
| `RECOVR.COB` |  | 5376 | MSCOBOL:RECOVR.COB |
| `RUNCOB.COM` | * | 18944 | MSCOBOL:RUNCOB.COM |
| `SEQCVT.COM` | * | 5376 | MSCOBOL:SEQCVT.COM |
| `SQUARO.COB` |  | 2304 | MSCOBOL:SQUARO.COB |
| `SQUARO.COM` | * | 1920 | USER:SQUARO.COM |

## G:

Turbo Pascal 3.01A, Pascal/MT+ 5.6.1, and Nevada Pascal 4.1. `TINST.COM` was not started.

118 files, 886784 bytes. 9 of 10 COM programs were started.

| File | Board | Bytes | From |
| --- | :---: | ---: | --- |
| `AMD9511X.CMD` |  | 128 | Pascal/MT+ 5.6.1 |
| `AMDIO.SRC` |  | 1280 | Pascal/MT+ 5.6.1 |
| `APUSUB.MAC` |  | 1664 | Pascal/MT+ 5.6.1 |
| `ARCTAN.PAS` |  | 2048 | Nevada/JRT Pascal 4.1 |
| `ATWNB.SRC` |  | 1920 | Pascal/MT+ 5.6.1 |
| `BCDREALS.ERL` |  | 3328 | Pascal/MT+ 5.6.1 |
| `CALC.SRC` |  | 2432 | Pascal/MT+ 5.6.1 |
| `CHN.MAC` |  | 1536 | Pascal/MT+ 5.6.1 |
| `CONVERTM.INT` |  | 3456 | Nevada/JRT Pascal 4.1 |
| `COS.PAS` |  | 1664 | Nevada/JRT Pascal 4.1 |
| `CPMRD.SRC` |  | 384 | Pascal/MT+ 5.6.1 |
| `CRTMAP.PAS` |  | 4992 | Nevada/JRT Pascal 4.1 |
| `CUSTOMIZ.INT` |  | 1280 | Nevada/JRT Pascal 4.1 |
| `CWT.MAC` |  | 1024 | Pascal/MT+ 5.6.1 |
| `DBUGHELP.TXT` |  | 896 | Pascal/MT+ 5.6.1 |
| `DEBUG.INT` |  | 384 | Nevada/JRT Pascal 4.1 |
| `DEBUGGER.ERL` |  | 11392 | Pascal/MT+ 5.6.1 |
| `DIS8080.COM` | * | 22784 | Pascal/MT+ 5.6.1 |
| `DIV.MAC` |  | 5248 | Pascal/MT+ 5.6.1 |
| `ERASE.INT` |  | 768 | Nevada/JRT Pascal 4.1 |
| `EXEC4.COM` | * | 24064 | Nevada/JRT Pascal 4.1 |
| `EXP.PAS` |  | 3712 | Nevada/JRT Pascal 4.1 |
| `FIBDEF.LIB` |  | 896 | Pascal/MT+ 5.6.1 |
| `FPREALS.ERL` |  | 7680 | Pascal/MT+ 5.6.1 |
| `FPRTNS.ERL` |  | 1408 | Pascal/MT+ 5.6.1 |
| `FULLHEAP.ERL` |  | 2432 | Pascal/MT+ 5.6.1 |
| `GET.SRC` |  | 1024 | Pascal/MT+ 5.6.1 |
| `HLT.MAC` |  | 384 | Pascal/MT+ 5.6.1 |
| `INDEX0.INT` |  | 9600 | Nevada/JRT Pascal 4.1 |
| `INDEX1.INT` |  | 6528 | Nevada/JRT Pascal 4.1 |
| `INDEX2.INT` |  | 1536 | Nevada/JRT Pascal 4.1 |
| `INDEXER.DOC` |  | 512 | Pascal/MT+ 5.6.1 |
| `INDEXER.PAS` |  | 6656 | Pascal/MT+ 5.6.1 |
| `IOCHK.BLD` |  | 128 | Pascal/MT+ 5.6.1 |
| `IOERR.SRC` |  | 512 | Pascal/MT+ 5.6.1 |
| `JGRAF.INT` |  | 3712 | Nevada/JRT Pascal 4.1 |
| `JGRAF.PAS` |  | 9856 | Nevada/JRT Pascal 4.1 |
| `JRTMAN.100` |  | 13952 | Nevada/JRT Pascal 4.1 |
| `JRTMAN.200` |  | 25216 | Nevada/JRT Pascal 4.1 |
| `JRTMAN.300` |  | 24192 | Nevada/JRT Pascal 4.1 |
| `JRTMAN.400` |  | 23296 | Nevada/JRT Pascal 4.1 |
| `JRTMAN.500` |  | 34688 | Nevada/JRT Pascal 4.1 |
| `JRTMAN.600` |  | 52992 | Nevada/JRT Pascal 4.1 |
| `JRTMAN.700` |  | 36096 | Nevada/JRT Pascal 4.1 |
| `JRTMAN.800` |  | 23040 | Nevada/JRT Pascal 4.1 |
| `JRTMAN.APP` |  | 20864 | Nevada/JRT Pascal 4.1 |
| `JRTMAN.TOC` |  | 4352 | Nevada/JRT Pascal 4.1 |
| `JRTTECH.NOT` |  | 2304 | Nevada/JRT Pascal 4.1 |
| `JSTAT.PAS` |  | 2944 | Nevada/JRT Pascal 4.1 |
| `LETTERS.INT` |  | 1280 | Nevada/JRT Pascal 4.1 |
| `LIBMT.COM` | * | 23808 | Pascal/MT+ 5.6.1 |
| `LINKER.INT` |  | 3712 | Nevada/JRT Pascal 4.1 |
| `LINKMT.COM` | * | 12032 | Pascal/MT+ 5.6.1 |
| `LN.PAS` |  | 1920 | Nevada/JRT Pascal 4.1 |
| `LOWER.PAS` |  | 1536 | Nevada/JRT Pascal 4.1 |
| `MC.HLP` |  | 4736 | TURBOP:MC.HLP |
| `MOD1.SRC` |  | 256 | Pascal/MT+ 5.6.1 |
| `MOD2.SRC` |  | 256 | Pascal/MT+ 5.6.1 |
| `MTERRS.TXT` |  | 4864 | Pascal/MT+ 5.6.1 |
| `MTPLUS.000` |  | 13056 | Pascal/MT+ 5.6.1 |
| `MTPLUS.001` |  | 11136 | Pascal/MT+ 5.6.1 |
| `MTPLUS.002` |  | 7168 | Pascal/MT+ 5.6.1 |
| `MTPLUS.003` |  | 7424 | Pascal/MT+ 5.6.1 |
| `MTPLUS.004` |  | 17024 | Pascal/MT+ 5.6.1 |
| `MTPLUS.005` |  | 8704 | Pascal/MT+ 5.6.1 |
| `MTPLUS.006` |  | 6272 | Pascal/MT+ 5.6.1 |
| `MTPLUS.COM` | * | 36224 | Pascal/MT+ 5.6.1 |
| `NEVASM.INT` |  | 14976 | Nevada/JRT Pascal 4.1 |
| `OVLMGR.MAC` |  | 14720 | Pascal/MT+ 5.6.1 |
| `PAS4.COM` | * | 21760 | Nevada/JRT Pascal 4.1 |
| `PAS40.LIB` |  | 14976 | Nevada/JRT Pascal 4.1 |
| `PAS400.INT` |  | 24576 | Nevada/JRT Pascal 4.1 |
| `PAS401.INT` |  | 6400 | Nevada/JRT Pascal 4.1 |
| `PAS402.INT` |  | 5248 | Nevada/JRT Pascal 4.1 |
| `PAS403.INT` |  | 4480 | Nevada/JRT Pascal 4.1 |
| `PAS404.INT` |  | 896 | Nevada/JRT Pascal 4.1 |
| `PAS405.INT` |  | 3456 | Nevada/JRT Pascal 4.1 |
| `PAS406.INT` |  | 3200 | Nevada/JRT Pascal 4.1 |
| `PASLIB.ERL` |  | 24960 | Pascal/MT+ 5.6.1 |
| `PICTURE.INT` |  | 5376 | Nevada/JRT Pascal 4.1 |
| `PINI.SRC` |  | 1664 | Pascal/MT+ 5.6.1 |
| `PROG.SRC` |  | 896 | Pascal/MT+ 5.6.1 |
| `PUT.SRC` |  | 384 | Pascal/MT+ 5.6.1 |
| `RANDOMIO.ERL` |  | 2688 | Pascal/MT+ 5.6.1 |
| `READ.ME` |  | 6784 | TURBOP:READ.ME |
| `RENAME.INT` |  | 896 | Nevada/JRT Pascal 4.1 |
| `RESETBIT.ASM` |  | 640 | Nevada/JRT Pascal 4.1 |
| `RNB.SRC` |  | 2304 | Pascal/MT+ 5.6.1 |
| `RNC.SRC` |  | 640 | Pascal/MT+ 5.6.1 |
| `ROVLMGR.ERL` |  | 896 | Pascal/MT+ 5.6.1 |
| `RST.MAC` |  | 3200 | Pascal/MT+ 5.6.1 |
| `SEARCH.INT` |  | 512 | Nevada/JRT Pascal 4.1 |
| `SETBIT.ASM` |  | 640 | Nevada/JRT Pascal 4.1 |
| `SIN.INT` |  | 640 | Nevada/JRT Pascal 4.1 |
| `SIN.PAS` |  | 1536 | Nevada/JRT Pascal 4.1 |
| `SPPFIX.COM` | * | 19840 | Pascal/MT+ 5.6.1 |
| `SQRT.INT` |  | 512 | Nevada/JRT Pascal 4.1 |
| `SQRT.PAS` |  | 1024 | Nevada/JRT Pascal 4.1 |
| `STRIP.CMD` |  | 128 | Pascal/MT+ 5.6.1 |
| `STRIP.SRC` |  | 4096 | Pascal/MT+ 5.6.1 |
| `TESTBIT.ASM` |  | 768 | Nevada/JRT Pascal 4.1 |
| `TINST.COM` |  | 25472 | TURBOP:TINST.COM |
| `TINST.DTA` |  | 4480 | TURBOP:TINST.DTA |
| `TINST.MSG` |  | 3968 | TURBOP:TINST.MSG |
| `TRAN9511.ERL` |  | 512 | Pascal/MT+ 5.6.1 |
| `TRAN9511.SRC` |  | 1408 | Pascal/MT+ 5.6.1 |
| `TRANCEND.ERL` |  | 3328 | Pascal/MT+ 5.6.1 |
| `TURBO.COM` | * | 30720 | TURBOP:TURBO.COM |
| `TURBO.MSG` |  | 1536 | TURBOP:TURBO.MSG |
| `TURBO.OVR` |  | 1152 | TURBOP:TURBO.OVR |
| `UTILMOD.ERL` |  | 384 | Pascal/MT+ 5.6.1 |
| `UTILMOD.SRC` |  | 1024 | Pascal/MT+ 5.6.1 |
| `VERIFY.INT` |  | 1024 | Nevada/JRT Pascal 4.1 |
| `WNC.SRC` |  | 384 | Pascal/MT+ 5.6.1 |
| `XBDOS.SRC` |  | 1024 | Pascal/MT+ 5.6.1 |
| `XREF.COM` | * | 26368 | Pascal/MT+ 5.6.1 |
| `XREF.DOC` |  | 768 | Pascal/MT+ 5.6.1 |
| `XREF.SRC` |  | 12928 | Pascal/MT+ 5.6.1 |

## H:

PL/I-80 1.4. `TE.COM` on this drive was not started. The editor that was opened is `I:TE.COM`.

68 files, 448640 bytes. 6 of 7 COM programs were started.

| File | Board | Bytes | From |
| --- | :---: | ---: | --- |
| `A.PLI` |  | 128 | PLI:A.PLI |
| `ACK.PLI` |  | 1024 | PLI:ACK.PLI |
| `ACKTST.PLI` |  | 1280 | PLI:ACKTST.PLI |
| `ALLTST.PLI` |  | 1152 | PLI:ALLTST.PLI |
| `ANNUITY.PLI` |  | 2432 | PLI:ANNUITY.PLI |
| `CALL.PLI` |  | 768 | PLI:CALL.PLI |
| `COPY.PLI` |  | 768 | PLI:COPY.PLI |
| `COPYLPT.PLI` |  | 2432 | PLI:COPYLPT.PLI |
| `CPMDIO.ASM` |  | 21632 | PLI:CPMDIO.ASM |
| `CREATE.PLI` |  | 1408 | PLI:CREATE.PLI |
| `DECPOLY.PLI` |  | 896 | PLI:DECPOLY.PLI |
| `DEMO.PLI` |  | 256 | PLI:DEMO.PLI |
| `DEPREC.PLI` |  | 10368 | PLI:DEPREC.PLI |
| `DFACT.PLI` |  | 768 | PLI:DFACT.PLI |
| `DIO80.DCL` |  | 128 | PLI:DIO80.DCL |
| `DIOCALLS.PLI` |  | 12288 | PLI:DIOCALLS.PLI |
| `DIOCOPY.PLI` |  | 3712 | PLI:DIOCOPY.PLI |
| `DIOMOD.DCL` |  | 1664 | PLI:DIOMOD.DCL |
| `DIORAND.PLI` |  | 4096 | PLI:DIORAND.PLI |
| `DIV2.ASM` |  | 1408 | PLI:DIV2.ASM |
| `DTEST.PLI` |  | 512 | PLI:DTEST.PLI |
| `ENTER.PLI` |  | 1664 | PLI:ENTER.PLI |
| `EXPR1.PLI` |  | 1792 | PLI:EXPR1.PLI |
| `EXPR2.PLI` |  | 2688 | PLI:EXPR2.PLI |
| `FCB.DCL` |  | 640 | PLI:FCB.DCL |
| `FDIV2.ASM` |  | 1792 | PLI:FDIV2.ASM |
| `FDTEST.PLI` |  | 512 | PLI:FDTEST.PLI |
| `FFACT.PLI` |  | 640 | PLI:FFACT.PLI |
| `FLTPOLY.PLI` |  | 896 | PLI:FLTPOLY.PLI |
| `FLTPOLY2.PLI` |  | 1024 | PLI:FLTPOLY2.PLI |
| `FSCAN.PLI` |  | 1408 | PLI:FSCAN.PLI |
| `HEXD.PLI` |  | 7424 | PLI:HEXD.PLI |
| `IFACT.PLI` |  | 640 | PLI:IFACT.PLI |
| `INVERT.PLI` |  | 896 | PLI:INVERT.PLI |
| `KEYFILE.PLI` |  | 896 | PLI:KEYFILE.PLI |
| `LABELS.PLI` |  | 896 | PLI:LABELS.PLI |
| `LIB.COM` | * | 7168 | PLI:LIB.COM |
| `LINK.COM` | * | 15744 | PLI:LINK.COM |
| `LOAN1.PLI` |  | 1280 | PLI:LOAN1.PLI |
| `LOAN2.PLI` |  | 6400 | PLI:LOAN2.PLI |
| `MAININVT.PLI` |  | 2048 | PLI:MAININVT.PLI |
| `MATSIZE.LIB` |  | 128 | PLI:MATSIZE.LIB |
| `MPMCALLA.PLI` |  | 13184 | PLI:MPMCALLA.PLI |
| `MPMCALLB.PLI` |  | 8320 | PLI:MPMCALLB.PLI |
| `MPMDIO.ASM` |  | 14848 | PLI:MPMDIO.ASM |
| `MPMDIO.DCL` |  | 1152 | PLI:MPMDIO.DCL |
| `NETWORK.PLI` |  | 8960 | PLI:NETWORK.PLI |
| `OPTIMIST.COM` | * | 8704 | PLI:OPTIMIST.COM |
| `OPTIMIST.PLI` |  | 1664 | PLI:OPTIMIST.PLI |
| `PLI.COM` | * | 8064 | PLI:PLI.COM |
| `PLI0.OVL` |  | 18048 | PLI:PLI0.OVL |
| `PLI1.OVL` |  | 34816 | PLI:PLI1.OVL |
| `PLI2.OVL` |  | 33792 | PLI:PLI2.OVL |
| `PLILIB.IRL` |  | 71808 | PLI:PLILIB.IRL |
| `RECORD.DCL` |  | 384 | PLI:RECORD.DCL |
| `RELNOTES.PRN` |  | 34688 | PLI:RELNOTES.PRN |
| `REPORT.PLI` |  | 1792 | PLI:REPORT.PLI |
| `RETRIEVE.PLI` |  | 1664 | PLI:RETRIEVE.PLI |
| `REVERSE.PLI` |  | 1408 | PLI:REVERSE.PLI |
| `REVERT.PLI` |  | 768 | PLI:REVERT.PLI |
| `RFACT.PLI` |  | 640 | PLI:RFACT.PLI |
| `RMAC.COM` | * | 13568 | PLI:RMAC.COM |
| `SAMPLE.PLI` |  | 1024 | PLI:SAMPLE.PLI |
| `TE.COM` |  | 19200 | PLI:TE.COM |
| `TEST.PLI` |  | 896 | PLI:TEST.PLI |
| `UPDATE.PLI` |  | 2048 | PLI:UPDATE.PLI |
| `XREF.COM` | * | 15488 | PLI:XREF.COM |
| `Z80.LIB` |  | 6016 | PLI:Z80.LIB |

## I:

TE 1.73, Perfect Writer 1.20, SuperWriter, VEDIT Plus, and Magic Wand. Only `TE.COM`, `PF.COM`, and `PW.COM` were started. The others need a terminal install.

95 files, 1289856 bytes. 3 of 18 COM programs were started.

| File | Board | Bytes | From |
| --- | :---: | ---: | --- |
| `ADDRESS.MSS` |  | 128 | Perfect Writer 1.20 |
| `ADVINTRO.MSS` |  | 16512 | Perfect Writer 1.20 |
| `AFFIXTAB.SPL` |  | 768 | Perfect Writer 1.20 |
| `CHANGE.COM` |  | 1920 | Magic Wand |
| `COMPARE.VDM` |  | 16512 | VEDIT Plus 2.33b |
| `CONFIG.COM` |  | 4864 | Magic Wand |
| `CPM.LRN` |  | 18688 | Perfect Writer 1.20 |
| `CV203.VDM` |  | 2304 | VEDIT Plus 2.33b |
| `DICTNARY.SPL` |  | 30208 | Perfect Writer 1.20 |
| `ED80INST.COM` |  | 18944 | SLRTOOL+:ED80INST.COM |
| `ED80INST.REL` |  | 21760 | SLRTOOL+:ED80INST.REL |
| `ED80INST.Z80` |  | 111872 | SLRTOOL+:ED80INST.Z80 |
| `EDIT.COM` |  | 16384 | Magic Wand |
| `EDITME1.MSS` |  | 1792 | Perfect Writer 1.20 |
| `EDITME2.MSS` |  | 1024 | Perfect Writer 1.20 |
| `EDITME3.MSS` |  | 512 | Perfect Writer 1.20 |
| `ERRATA.DOC` |  | 10752 | VEDIT Plus 2.33b |
| `FILER.MSS` |  | 256 | Perfect Writer 1.20 |
| `FRED` |  | 384 | SuperWriter 1.02 |
| `FUNCTS.TXT` |  | 17664 | Perfect Writer 1.20 |
| `HOWTO.EDI` |  | 896 | Magic Wand |
| `INCRT.DAT` |  | 10624 | SuperWriter 1.02 |
| `INMENU.DAT` |  | 13824 | SuperWriter 1.02 |
| `INMENU1.DAT` |  | 14336 | SuperWriter 1.02 |
| `INMENU2.DAT` |  | 4224 | SuperWriter 1.02 |
| `INSTALL.COM` |  | 32512 | VEDIT Plus 2.33b |
| `INSTALL.INI` |  | 8704 | VEDIT Plus 2.33b |
| `INSW.COM` |  | 9344 | SuperWriter 1.02 |
| `INSW.HLP` |  | 8448 | SuperWriter 1.02 |
| `INSW.OVL` |  | 16512 | SuperWriter 1.02 |
| `INTMOD.COM` |  | 23040 | VEDIT Plus 2.33b |
| `KEYS.ART` |  | 2560 | VEDIT Plus 2.33b |
| `LABEL.TXT` |  | 128 | Perfect Writer 1.20 |
| `LABEL2.TXT` |  | 128 | Perfect Writer 1.20 |
| `LAWDICT.SPL` |  | 30208 | Perfect Writer 1.20 |
| `LC.COM` |  | 2048 | Magic Wand |
| `LESSON0` |  | 4224 | Perfect Writer 1.20 |
| `LESSON1` |  | 15104 | Perfect Writer 1.20 |
| `LESSON2` |  | 10752 | Perfect Writer 1.20 |
| `LESSON3` |  | 9472 | Perfect Writer 1.20 |
| `LESSON4` |  | 3712 | Perfect Writer 1.20 |
| `LESSON5` |  | 7424 | Perfect Writer 1.20 |
| `LESSON6` |  | 7808 | Perfect Writer 1.20 |
| `LESSON7` |  | 13440 | Perfect Writer 1.20 |
| `MAINTAIN.COM` |  | 13312 | SuperWriter 1.02 |
| `MEDDICT.SPL` |  | 30208 | Perfect Writer 1.20 |
| `MENU.COM` |  | 21376 | Perfect Writer 1.20 |
| `MENU.INI` |  | 640 | VEDIT Plus 2.33b |
| `MENU.VDM` |  | 6912 | VEDIT Plus 2.33b |
| `NEWCRT.DOC` |  | 8576 | VEDIT Plus 2.33b |
| `PF.COM` | * | 35712 | Perfect Writer 1.20 |
| `PF.DAT` |  | 5120 | Perfect Writer 1.20 |
| `PFCONFIG.COM` |  | 40704 | Perfect Writer 1.20 |
| `PP.COM` |  | 23296 | Perfect Writer 1.20 |
| `PRACTICE.MSS` |  | 256 | Perfect Writer 1.20 |
| `PRINT.COM` |  | 20224 | Magic Wand |
| `PRINT.EXC` |  | 1152 | VEDIT Plus 2.33b |
| `PRNT1640.HEX` |  | 1408 | Magic Wand |
| `PRNT630.HEX` |  | 1408 | Magic Wand |
| `PW.COM` | * | 35072 | Perfect Writer 1.20 |
| `PW.HLP` |  | 2048 | Perfect Writer 1.20 |
| `PW.SWP` |  | 66560 | Perfect Writer 1.20 |
| `PW.SYM` |  | 1664 | Perfect Writer 1.20 |
| `README.1ST` |  | 896 | Perfect Writer 1.20 |
| `README.BAK` |  | 896 | Perfect Writer 1.20 |
| `README.CRT` |  | 34048 | VEDIT Plus 2.33b |
| `SORT.VDM` |  | 5120 | VEDIT Plus 2.33b |
| `SPELLER.MSS` |  | 384 | Perfect Writer 1.20 |
| `STRIPV.VDM` |  | 1792 | VEDIT Plus 2.33b |
| `SW.COM` |  | 29184 | SuperWriter 1.02 |
| `SW.DIC` |  | 56576 | SuperWriter 1.02 |
| `SW.HLP` |  | 36096 | SuperWriter 1.02 |
| `SW1.HLP` |  | 640 | SuperWriter 1.02 |
| `SW1.OVL` |  | 12928 | SuperWriter 1.02 |
| `SW2.OVL` |  | 34304 | SuperWriter 1.02 |
| `SW3.OVL` |  | 4096 | SuperWriter 1.02 |
| `SW31.OVL` |  | 30336 | SuperWriter 1.02 |
| `TE.COM` | * | 19200 | SYS:TE.COM |
| `TERMXTP1.ASM` |  | 6912 | Magic Wand |
| `TERMXTP1.HEX` |  | 1536 | Magic Wand |
| `TEST.FIN` |  | 640 | Perfect Writer 1.20 |
| `TEST.MSS` |  | 512 | Perfect Writer 1.20 |
| `TEXT1.MSS` |  | 896 | Perfect Writer 1.20 |
| `TEXT2.MSS` |  | 640 | Perfect Writer 1.20 |
| `TEXT3A.MSS` |  | 768 | Perfect Writer 1.20 |
| `TEXT3B.MSS` |  | 768 | Perfect Writer 1.20 |
| `TEXT4.MSS` |  | 1408 | Perfect Writer 1.20 |
| `TEXT5.MSS` |  | 512 | Perfect Writer 1.20 |
| `TEXT6.MSS` |  | 1280 | Perfect Writer 1.20 |
| `VEDIT.COM` |  | 32512 | VEDIT Plus 2.33b |
| `VPEHELP.HLP` |  | 10368 | VEDIT Plus 2.33b |
| `VPHELP.HLP` |  | 30336 | VEDIT Plus 2.33b |
| `VPLUS8C.SET` |  | 34048 | VEDIT Plus 2.33b |
| `VPLUSZC.SET` |  | 32512 | VEDIT Plus 2.33b |
| `WHATS.NEW` |  | 9344 | VEDIT Plus 2.33b |

## J:

SuperCalc 2, Multiplan 1.06, and dBASE II. `INSTALL.COM`, `DBINSTL.COM`, and `MAINTAIN.COM` were not started.

40 files, 477824 bytes. 6 of 9 COM programs were started.

| File | Board | Bytes | From |
| --- | :---: | ---: | --- |
| `BRKEVN.CAL` |  | 4096 | SuperCalc 2 |
| `BUDGET.CAL` |  | 1280 | SuperCalc 2 |
| `CHECKS.CAL` |  | 3328 | SuperCalc 2 |
| `DATTIM.COM` | * | 2304 | SuperCalc 2 |
| `DBASE.COM` | * | 21376 | dBASE II 2.43 |
| `DBASEMSG.TXT` |  | 52992 | dBASE II 2.43 |
| `DBASEOVR.COM` | * | 43776 | dBASE II 2.43 |
| `DBINSTL.COM` |  | 14464 | dBASE II 2.43 |
| `HELP.CMD` |  | 1408 | dBASE II 2.43 |
| `HELP.DBF` |  | 15872 | dBASE II 2.43 |
| `HELP.DOC` |  | 2304 | dBASE II 2.43 |
| `HELP.NDX` |  | 3072 | dBASE II 2.43 |
| `HELP1.ZIP` |  | 1536 | dBASE II 2.43 |
| `HELP2.CMD` |  | 768 | dBASE II 2.43 |
| `HELP2.ZIP` |  | 1280 | dBASE II 2.43 |
| `HELP3.CMD` |  | 896 | dBASE II 2.43 |
| `HELP3.ZIP` |  | 1920 | dBASE II 2.43 |
| `HELP4.CMD` |  | 896 | dBASE II 2.43 |
| `HELP4.ZIP` |  | 1920 | dBASE II 2.43 |
| `HELP5.CMD` |  | 384 | dBASE II 2.43 |
| `INSTALL.COM` |  | 6528 | Multiplan 1.06 |
| `INSTALL.DAT` |  | 26496 | Multiplan 1.06 |
| `INSTALL.LD` |  | 30464 | Multiplan 1.06 |
| `INSTALL.MSG` |  | 11904 | Multiplan 1.06 |
| `INSTALL.SPC` |  | 256 | Multiplan 1.06 |
| `MAINTAIN.COM` |  | 13312 | SuperCalc 2 |
| `MP.COD` |  | 44032 | Multiplan 1.06 |
| `MP.COM` | * | 16896 | Multiplan 1.06 |
| `MP.HLP` |  | 42752 | Multiplan 1.06 |
| `MP40` |  | 6400 | Multiplan 1.06 |
| `MP80` |  | 6400 | Multiplan 1.06 |
| `NOTE` |  | 128 | dBASE II 2.43 |
| `SAMPLE.CAL` |  | 5120 | SuperCalc 2 |
| `SC2.COM` | * | 28544 | SuperCalc 2 |
| `SC2.HLP` |  | 14208 | SuperCalc 2 |
| `SC2.OVL` |  | 20224 | SuperCalc 2 |
| `SDI.COM` | * | 9344 | SuperCalc 2 |
| `SDI.OVL` |  | 15744 | SuperCalc 2 |
| `TEN.CAL` |  | 1280 | SuperCalc 2 |
| `TENMIN.CAL` |  | 1920 | SuperCalc 2 |

## K:

Zork I release 88 serial 840726, Zork II release 48 serial 840904, Zork III release 15 serial 830331, and Enchanter release 10 serial 830810.

9 files, 401536 bytes. 4 of 4 COM programs were started.

| File | Board | Bytes | From |
| --- | :---: | ---: | --- |
| `ENCHANTE.COM` | * | 8192 | Enchanter r10 |
| `ENCHANTE.DAT` |  | 109568 | Enchanter r10 |
| `FILE_ID.DIZ` |  | 128 | ZORK:FILE_ID.DIZ |
| `ZORK1.COM` | * | 8704 | ZORK:ZORK1.COM |
| `ZORK1.DAT` |  | 84992 | ZORK:ZORK1.DAT |
| `ZORK2.COM` | * | 8704 | ZORK image block 41 |
| `ZORK2.DAT` |  | 89984 | ZORK image block 44 |
| `ZORK3.COM` | * | 8704 | ZORK image block 66 |
| `ZORK3.DAT` |  | 82560 | ZORK image block 130 |

## L:

Colossal Cave. The program loads. The message text on the console is cut off.

10 files, 184074 bytes. 1 of 1 COM programs were started.

| File | Board | Bytes | From |
| --- | :---: | ---: | --- |
| `ADVENTUR.COM` | * | 39168 | Adventure |
| `ADVENTUR.DOC` |  | 1152 | Adventure |
| `ADVENTUR.MSG` |  | 132362 | Adventure |
| `ATAB.DAT` |  | 1280 | Adventure |
| `COMMON.DAT` |  | 3584 | Adventure |
| `KTAB.DAT` |  | 640 | Adventure |
| `LTEXT.DAT` |  | 384 | Adventure |
| `RTEXT.DAT` |  | 512 | Adventure |
| `STEXT.DAT` |  | 384 | Adventure |
| `TRAVEL.DAT` |  | 4608 | Adventure |

## M:

Games and USER demos. Picture demos after `MAND.COM` were not started. `SIMPLE.COM` counts forever on port 00h. `FILECOPY.COM` and `LUTCALC.COM` write the disk through FatFs.

47 files, 538809 bytes. 10 of 26 COM programs were started.

| File | Board | Bytes | From |
| --- | :---: | ---: | --- |
| `AES-DEMO.COM` | * | 9216 | USER:AES-DEMO.COM |
| `AES256.C` |  | 13012 | USER:AES256.C |
| `ALL.INC` |  | 388 | ITDARK:ALL.INC |
| `ANSI.INC` |  | 406 | ITDARK:ANSI.INC |
| `CATCHUM.COM` |  | 28160 | Catchum |
| `CATCHUM.DAT` |  | 512 | Catchum |
| `CPM.INC` |  | 112 | ITDARK:CPM.INC |
| `DEBUG.INC` |  | 2238 | ITDARK:DEBUG.INC |
| `DEMO.C` |  | 2290 | USER:DEMO.C |
| `ELIZA.COM` | * | 8192 | USER:ELIZA.COM |
| `FILECOPY.COM` |  | 29696 | USER:FILECOPY.COM |
| `FLOAT.COM` | * | 8832 | USER:FLOAT.COM |
| `FTEST.COM` | * | 6912 | USER:FTEST.COM |
| `GRAPHICS.INC` |  | 5325 | ITDARK:GRAPHICS.INC |
| `HELLOWC.COM` | * | 6272 | USER:HELLOWC.COM |
| `HELLOWN.COM` | * | 3456 | USER:HELLOWN.COM |
| `INPUT.INC` |  | 403 | ITDARK:INPUT.INC |
| `ITDARK80.COM` |  | 23296 | ITDARK:ITDARK80.COM |
| `ITDARK80.LBR` |  | 92160 | ITDARK:ITDARK80.LBR |
| `ITDARK80.PAS` |  | 387 | ITDARK:ITDARK80.PAS |
| `ITEMS.INC` |  | 3402 | ITDARK:ITEMS.INC |
| `LADCONF.COM` |  | 22528 | USER:LADCONF.COM |
| `LADDER.COM` |  | 39936 | USER:LADDER.COM |
| `LADDER.DAT` |  | 512 | USER:LADDER.DAT |
| `LUTCALC.COM` |  | 28288 | USER:LUTCALC.COM |
| `MAIN.INC` |  | 1027 | ITDARK:MAIN.INC |
| `MAND.COM` | * | 640 | USER:MAND.COM |
| `MAND.HEX` |  | 1536 | USER:MAND.HEX |
| `MANDEL.COM` |  | 2944 | USER:MANDEL.COM |
| `MANDEL80.COM` |  | 2304 | USER:MANDEL80.COM |
| `MANDEL80.HEX` |  | 6400 | USER:MANDEL80.HEX |
| `MANDLUT.COM` |  | 2304 | USER:MANDLUT.COM |
| `MANDTAB.COM` |  | 2944 | USER:MANDTAB.COM |
| `MONSTER.INC` |  | 3863 | ITDARK:MONSTER.INC |
| `PASSTTY.COM` |  | 3584 | USER:PASSTTY.COM |
| `PASSWORD.COM` |  | 3456 | USER:PASSWORD.COM |
| `PLAYER.INC` |  | 2421 | ITDARK:PLAYER.INC |
| `ROOM.INC` |  | 10411 | ITDARK:ROOM.INC |
| `SIMPLE.COM` | * | 1792 | USER:SIMPLE.COM |
| `STAR32.COM` |  | 39552 | USER:STAR32.COM |
| `STAR32F.COM` |  | 40192 | USER:STAR32F.COM |
| `STARTREK.BAS` |  | 20992 | USER:STARTREK.BAS |
| `STARTREK.COM` |  | 39936 | USER:STARTREK.COM |
| `TEST.COM` | * | 3456 | USER:TEST.COM |
| `TYPES.INC` |  | 3396 | ITDARK:TYPES.INC |
| `UMCHESS.COM` |  | 7936 | USER:UMCHESS.COM |
| `Z80DAA.COM` | * | 1792 | USER:Z80DAA.COM |

## N:

FORTRAN-80 3.44, with its own L80, M80, LIB, CREF80, and FORLIB.

20 files, 147072 bytes. 6 of 6 COM programs were started.

| File | Board | Bytes | From |
| --- | :---: | ---: | --- |
| `CPMIO.MAC` |  | 1792 | FORTRAN-80 3.44 |
| `CRCKLIST.CRC` |  | 640 | FORTRAN-80 3.44 |
| `CREF80.COM` | * | 3968 | FORTRAN-80 3.44 |
| `DSKDRV.MAC` |  | 17152 | FORTRAN-80 3.44 |
| `DTBF.MAC` |  | 768 | FORTRAN-80 3.44 |
| `F80.COM` | * | 27264 | FORTRAN-80 3.44 |
| `FCHAIN.MAC` |  | 9344 | FORTRAN-80 3.44 |
| `FORLIB.REL` |  | 26752 | FORTRAN-80 3.44 |
| `INIT.MAC` |  | 1280 | FORTRAN-80 3.44 |
| `IOINIT.MAC` |  | 768 | FORTRAN-80 3.44 |
| `L80.COM` | * | 10752 | FORTRAN-80 3.44 |
| `LIB.COM` | * | 4736 | FORTRAN-80 3.44 |
| `LPTDRV.MAC` |  | 1408 | FORTRAN-80 3.44 |
| `LUNTB.MAC` |  | 384 | FORTRAN-80 3.44 |
| `M80.COM` | * | 20096 | FORTRAN-80 3.44 |
| `PI.COM` | * | 8704 | FORTRAN-80 3.44 |
| `PI.FOR` |  | 768 | FORTRAN-80 3.44 |
| `PI.PRN` |  | 5248 | FORTRAN-80 3.44 |
| `PI.REL` |  | 1024 | FORTRAN-80 3.44 |
| `TTYDRV.MAC` |  | 4224 | FORTRAN-80 3.44 |

## O:

FTL Modula-2 1.30, DX-Forth 4.44, ALGOL-M, and CBASIC 2.8. `FORTH.COM` was the Forth that ran. `DX.COM` and `FORTHF.COM` were not started.

97 files, 1586338 bytes. 10 of 22 COM programs were started.

| File | Board | Bytes | From |
| --- | :---: | ---: | --- |
| `ADM3.MOD` |  | 4096 | ALGOL-M |
| `ALGINTRO.TXT` |  | 8178 | ALGOL-M |
| `ALGOLM.COM` | * | 13568 | ALGOL-M |
| `ALGSTART.TXT` |  | 2739 | ALGOL-M |
| `ARRAY.ALG` |  | 2944 | ALGOL-M |
| `ASM.COM` |  | 40960 | FTL Modula-2 1.30 |
| `ASM.SCR` |  | 23552 | DX-Forth 4.44 |
| `ASM.TXT` |  | 20992 | DX-Forth 4.44 |
| `ASMCOND.SCR` |  | 2048 | DX-Forth 4.44 |
| `ASMFILES.LBR` |  | 10368 | FTL Modula-2 1.30 |
| `ASMTEST.SCR` |  | 30720 | DX-Forth 4.44 |
| `ASMXTRCT.SUB` |  | 384 | FTL Modula-2 1.30 |
| `BLK2TXT.SCR` |  | 16384 | DX-Forth 4.44 |
| `BREAKPT.SCR` |  | 3072 | DX-Forth 4.44 |
| `CBASIC.COM` | * | 21504 | CBASIC 2.8 |
| `CBASXREF.COM` | * | 7168 | CBASIC 2.8 |
| `CHANGES.TXT` |  | 4224 | DX-Forth 4.44 |
| `COMERR.TXT` |  | 1595 | ALGOL-M |
| `CONTROL.DAT` |  | 256 | FTL Modula-2 1.30 |
| `CRUN.COM` | * | 17920 | CBASIC 2.8 |
| `DEFFILES.LBR` |  | 38016 | FTL Modula-2 1.30 |
| `DEFXTRCT.SUB` |  | 512 | FTL Modula-2 1.30 |
| `DISCLAIM.TXT` |  | 512 | DX-Forth 4.44 |
| `DOSLIB.SCR` |  | 64512 | DX-Forth 4.44 |
| `DX.COM` |  | 29056 | DX-Forth 4.44 |
| `DXFORTH.GLO` |  | 104576 | DX-Forth 4.44 |
| `DXFORTH.TXT` |  | 38272 | DX-Forth 4.44 |
| `DXFORTH.WDS` |  | 3712 | DX-Forth 4.44 |
| `EDITSTAT.DAT` |  | 128 | FTL Modula-2 1.30 |
| `EDLIN.SCR` |  | 16384 | DX-Forth 4.44 |
| `EDLIN.TXT` |  | 4608 | DX-Forth 4.44 |
| `ERRMSG.DAT` |  | 4992 | FTL Modula-2 1.30 |
| `EXTEND.SCR` |  | 3072 | DX-Forth 4.44 |
| `FCOPY.SCR` |  | 7168 | DX-Forth 4.44 |
| `FILES.TXT` |  | 2688 | DX-Forth 4.44 |
| `FILE_ID.DIZ` |  | 1152 | DX-Forth 4.44 |
| `FORTH.COM` | * | 22016 | DX-Forth 4.44 |
| `FORTHF.COM` |  | 25856 | DX-Forth 4.44 floating build, file was FORTH-F.COM |
| `HANOI.ALG` |  | 1280 | ALGOL-M |
| `HITHERE.COM` | * | 6144 | FTL Modula-2 1.30 |
| `HITHERE.MOD` |  | 256 | FTL Modula-2 1.30 |
| `HLOCALS.SCR` |  | 2048 | DX-Forth 4.44 |
| `INSTALL.COM` |  | 12928 | DX-Forth 4.44 |
| `INSTALL.DTA` |  | 5120 | DX-Forth 4.44 |
| `INSTALL.SCR` |  | 52224 | DX-Forth 4.44 |
| `KERNEL.Z80` |  | 48768 | DX-Forth 4.44 |
| `LIMA.COM` |  | 29696 | FTL Modula-2 1.30 |
| `LIMA.MOD` |  | 25472 | FTL Modula-2 1.30 |
| `LIST.MOD` |  | 3840 | FTL Modula-2 1.30 |
| `LOCALS.SCR` |  | 11264 | DX-Forth 4.44 |
| `LUNAR.ALG` |  | 1152 | ALGOL-M |
| `M2.COM` | * | 34816 | FTL Modula-2 1.30 |
| `M2OVL.OVR` |  | 20864 | FTL Modula-2 1.30 |
| `MAKEF.SUB` |  | 384 | DX-Forth 4.44 |
| `MD.COM` |  | 34816 | FTL Modula-2 1.30 |
| `ME.COM` |  | 35840 | FTL Modula-2 1.30 |
| `MEDUMB.COM` |  | 37888 | FTL Modula-2 1.30 |
| `MEMCHECK.COM` | * | 512 | FTL Modula-2 1.30 |
| `MISC.SCR` |  | 91136 | DX-Forth 4.44 |
| `MISER.SCR` |  | 8192 | DX-Forth 4.44 |
| `ML.COM` |  | 41984 | FTL Modula-2 1.30 |
| `MLU.COM` |  | 13312 | FTL Modula-2 1.30 |
| `MODFILES.LBR` |  | 55040 | FTL Modula-2 1.30 |
| `MODULA2.LBR` |  | 96384 | FTL Modula-2 1.30 |
| `MODXTRCT.SUB` |  | 384 | FTL Modula-2 1.30 |
| `MULTI.SCR` |  | 12288 | DX-Forth 4.44 |
| `MULTI.TXT` |  | 10496 | DX-Forth 4.44 |
| `MULTI2.SCR` |  | 12288 | DX-Forth 4.44 |
| `NEWAPP.SCR` |  | 15360 | DX-Forth 4.44 |
| `NEWAPP.TXT` |  | 8832 | DX-Forth 4.44 |
| `OPSASM.DAT` |  | 4480 | FTL Modula-2 1.30 |
| `OVERLAY.SCR` |  | 6144 | DX-Forth 4.44 |
| `PERM.ALG` |  | 1408 | ALGOL-M |
| `PROF8512.SUB` |  | 256 | FTL Modula-2 1.30 |
| `README.1ST` |  | 512 | DX-Forth 4.44 |
| `README.NOW` |  | 768 | FTL Modula-2 1.30 |
| `RUNALG.COM` | * | 14336 | ALGOL-M |
| `RUNERR.TXT` |  | 1730 | ALGOL-M |
| `SCOPY.SCR` |  | 24576 | DX-Forth 4.44 |
| `SED.SCR` |  | 30720 | DX-Forth 4.44 |
| `SED.TXT` |  | 5248 | DX-Forth 4.44 |
| `SED64.SCR` |  | 30720 | DX-Forth 4.44 |
| `SETSEARC.COM` |  | 3840 | FTL Modula-2 1.30 |
| `SETTERM.COM` |  | 22528 | FTL Modula-2 1.30 |
| `SORT.ALG` |  | 1792 | ALGOL-M |
| `SSED.SCR` |  | 2048 | DX-Forth 4.44 |
| `STKCHK.SCR` |  | 2048 | DX-Forth 4.44 |
| `SYMFILES.LBR` |  | 24704 | FTL Modula-2 1.30 |
| `TED.F` |  | 11776 | DX-Forth 4.44 |
| `TED.TXT` |  | 2944 | DX-Forth 4.44 |
| `TERMINAL.DAT` |  | 5376 | FTL Modula-2 1.30 |
| `TOOLS.SCR` |  | 23552 | DX-Forth 4.44 |
| `TXT2BLK.SCR` |  | 17408 | DX-Forth 4.44 |
| `UNLOAD2.COM` | * | 896 | FTL Modula-2 1.30 |
| `WHATSNEW.TXT` |  | 4096 | DX-Forth 4.44 |
| `WILDEXP.F` |  | 256 | DX-Forth 4.44 |
| `ZINS.SCR` |  | 11264 | DX-Forth 4.44 |

## P:

Manx Aztec C 1.06B. Each tool signed on. No program was compiled.

23 files, 235203 bytes. 7 of 7 COM programs were started.

| File | Board | Bytes | From |
| --- | :---: | ---: | --- |
| `ARCV.COM` | * | 3968 | Aztec C 1.06B |
| `AS.COM` | * | 23168 | Aztec C 1.06B |
| `C.LIB` |  | 35328 | Aztec C 1.06B |
| `CC.COM` | * | 38400 | Aztec C 1.06B |
| `CTYPE.H` |  | 618 | Aztec C 1.06B headers |
| `CZ.COM` | * | 38144 | Aztec C 1.06B |
| `ERRNO.H` |  | 234 | Aztec C 1.06B headers |
| `FCNTL.H` |  | 151 | Aztec C 1.06B headers |
| `IO.H` |  | 1615 | Aztec C 1.06B headers |
| `LIBC.H` |  | 1068 | Aztec C 1.06B headers |
| `LIBUTIL.COM` | * | 16128 | Aztec C 1.06B |
| `LN.COM` | * | 23040 | Aztec C 1.06B |
| `M.LIB` |  | 25344 | Aztec C 1.06B |
| `MATH.H` |  | 308 | Aztec C 1.06B headers |
| `OVBGN.O80` |  | 256 | Aztec C 1.06B |
| `OVLOADER.O80` |  | 768 | Aztec C 1.06B |
| `PUTERR.O` |  | 128 | Aztec C 1.06B |
| `R.COM` | * | 16384 | Aztec C 1.06B |
| `R.LIB` |  | 2944 | Aztec C 1.06B |
| `SETJMP.H` |  | 116 | Aztec C 1.06B headers |
| `SGTTY.H` |  | 689 | Aztec C 1.06B headers |
| `STDIO.H` |  | 1284 | Aztec C 1.06B headers |
| `T.LIB` |  | 5120 | Aztec C 1.06B |

## Added from the archives

Versions below were read from the files after unpacking.

- **B:** DSD-80. `DSDZANSI.COM` is the Z80 ANSI build and `DSDANSI.COM` is the other ANSI build, plus `DSD.HLP`. Source: riwide `#dsd80.lbr`.

- **D:** BDS C 1.60. `CC.COM`, `CC2.COM`, `CLINK.COM`, `CLIB.COM`, `CCONFIG.COM`, and the CRL libraries and headers. Leor Zolman, 1982–1984. The extra archiver tools in that library were left on A:. Source: riwide `#bdsc160.lbr`.

- **E:** Zedcor ZBASIC 3.03, 14 January 1986. `ZBASIC.COM` and `ZBASIC.HLP`. Source: riwide `#zbasic.lbr`.

- **G:** Pascal/MT+ 5.6.1 (`MTPLUS.COM`, `LINKMT.COM`, `LIBMT.COM`, the ERL libraries) and Nevada Pascal 4.1, which is JRT Pascal (`PAS4.COM`, `EXEC4.COM`, `PAS40.LIB`, and the INT overlays). Turbo Pascal 3.01A was already here. Nevada's `READ.ME` was not copied because Turbo already uses that name. Sources: riwide `#mtplus.lbr` and `#nvpas41.lbr`.

- **I:** Perfect Writer 1.20 (`PW.COM`, the Kaypro ADM-3A / Wyse package, including the swap file and dictionaries), SuperWriter 1.02 (`SW.COM` and its overlays), VEDIT Plus 2.33b (27 April 1987), and Magic Wand (`EDIT.COM`, `PRINT.COM`, `CONFIG.COM`). TE 1.73 and the ED80 installer were already here. These need a terminal install before full-screen editing. `PFCONFIG`, VEDIT `INSTALL.COM`, and Magic Wand `CONFIG.COM` are the installers. Sources: riwide `#pw120.lbr`, `#SW102.LBR`, `#VEDIT.LBR`, `#MAGICW.LBR`.

- **J:** SuperCalc 2 (`SC2.COM`, `SC2.OVL`, help, and the `.CAL` samples), Microsoft Multiplan (`MP.COM`, `MP.COD`, and `INSTALL.COM` 1.02), and dBASE II. The dBASE help text identifies itself as help 1.17 for dBASE II 2.43. SuperCalc's own `INSTALL.COM` was left out so Multiplan can keep that filename. SuperCalc's banner says it is already a CP/M 2.2 build. Sources: riwide `#sc2.lbr`, `#mplan.lbr`, `#dbase.lbr`.

- **K:** Enchanter release 10, serial 830810. The story checksum matches. `ENCHANTE.COM` and `ENCHANTE.DAT`. Source: `G/GAMES/ZORK/` in the R Lee archive. The Zork stories already on this drive are unchanged.

- **L:** Colossal Cave. `ADVENTUR.COM` opens `ADVENTUR.MSG` and the DAT tables (`LTEXT`, `STEXT`, `ATAB`, `TRAVEL`, `KTAB`, `RTEXT`, `COMMON`). The message file in the archive was squeezed; the copy here is the unsqueezed text, and it starts at the end of the road and the small brick building. Source: `G/GAMES/ADVENTURE/` in the R Lee archive.

- **O:** FTL Modula-2 1.30 (`M2.COM`, `ML.COM`, the overlays, and the library LBRs; `MEMCHECK.COM` prints the version), DX-Forth 4.44 (`DX.COM`, `FORTH.COM`, and `FORTHF.COM`), ALGOL-M (`ALGOLM.COM`, `RUNALG.COM`, and a few `.ALG` samples), and CBASIC 2.8 (`CBASIC.COM` and `CRUN.COM`). DX-Forth is supplied set for a Televideo 912 and a 4 MHz CPU. `INSTALL.COM` on this drive is the Forth installer. `FORTHF.COM` is the floating-point build; the archive named it `FORTH-F.COM`, which is not a CP/M 2.2 filename. Sources: riwide `#ftl-m2.lbr`, `cpm.z80.de` `DXCPM444.ZIP` and `cbasic80.zip`, R Lee `A/ALGOL/`.

- **P:** Manx Aztec C 1.06B. `CC.COM`, `CZ.COM`, `AS.COM`, `LN.COM`, the libraries, and the headers that were packed in `HEADER.ARC`. The R Lee tree has 1.06B, not 1.06D. Source: `M/MANX/AZTEC_C/V1-06B/`.

## Left in the images

- NZCOM.CPM, apart from CRUNCH, UNCRUNCH, LBREXT, and LPUT. NZ-COM replaces the CCP and the BDOS.

- YASH.COM, YASH85.COM, YASHCF.COM, YASH85CF.COM. Those are the CP/M-IDE shell tools.

- MOVCPM.COM and SYSGEN.COM. This ROM has no system tracks to write.

- INFO.COM. Its banner is RunCPM System Information v1.0.

- SYS Z80ASM.COM. It differs from the SLRTOOL+ binary and carries a RunCPM tag.

- SLR180.COM, 180FIG.COM, and SLR180.DOC. Those target the HD64180.

- NZLNKFIX.ZEX and Z3SLR.REL. Those are Z-System pieces.

- TEMPLATE.CPM. The directory entries have blank names and no files.

- USER music modules (PT3), the 1 MB binary files 1M.TXT, 1MA.TXT, and RANDOM1.TXT, MAND180.COM and MAND180.HEX, CPSKER.HEX (an Intel hex of the same Kermit that is already KERMIT.COM), and CPVGEN.HEX (an Intel hex org'd at 7000h, not a COM).

- The loose files in `DRI-CPM22/` (POWER, MD5Z80, MD5I85, DMAP) are not inside a container, so they are not in this seed.

- John Elliott's generic CP/M page is almost all CP/M 3. PPIP 1.9 and the UU tools are packed as ARC method 8 and a PMARC self-extractor, and those were not unpacked.

- Borland Turbo Modula-2 1.00. FTL Modula-2 already uses `M2.COM`.

- Vezza, WordStar, and Small-C. The copies that turned up were not a plain CP/M 2.2 COM set.

- Pascal/Z. The earlier pass left it out.

- ZORK.CPM also holds Zork II release 22 (serial 830331) and a Zork III release 17 header (serial 840727, block 69). Release 22 is older than the release 48 story on K:. The release 17 body does not match its header checksum.

- Directory entries whose blocks are empty holes:

  - F: SQUARO.$P from MSCOBOL (128 zero bytes)


## Quick check

The container files were read back from their block lists. The archive files were unpacked and checked for a version banner, a real COM or story header, and a CP/M 2.2 note where the program has one. Empty extracts and filenames CP/M 2.2 cannot store were left out. The Zork II story, the Zork III story, and the Zork III interpreter are the checksum-valid spans described under K:. The Zork II interpreter is the directory's block 41 image, extended from the recorded 8064 bytes to 8704 so it matches Zork I. The extra bytes are the same as Zork I, and the gap after them is zero. Enchanter's story checksum matches. A COM whose first byte is not C3 can still be a real program. Hi-Tech passes, Perfect Writer, ALGOL-M, and a few SLR tools are stored that way.

Strings worth a look when these are run on the board:

- HEXD.COM contains "Later CP/M or MP/M Version Required".

- Several SLR 1.32 binaries contain "CP/M Emulator Required". Z80ASM+ does not use that sentence. The 1.32 copy from SLRTOOL+ does.

- MBAS85.COM is BASIC-85 5.29. MBASIC.COM beside it is BASIC-80 5.21.

- BBC BASIC checks the processor and the CP/M version before it starts.

- The three Zork stories pass the Z-machine checksum. Zork III release 17 is in the image and does not.
