# ftpsrv (PS5 14.40 Support)
This is a simple FTP server that can be executed on a Playstation 4 or
Playstation 5 that has been jailbroken and is running an ELF loader.
The FTP server accepts connections on port `2121`.

## PS5 Firmware 14.40 Support
- **Status:** Tested and verified on real retail PS5 hardware running firmware **14.40** (2026-12-24).
- **Verified behavior:** Listens on port `2121` (anonymous, passive, binary); measured **27.02 MiB/s upload** and **24.85 MiB/s download** over Wi-Fi (100 MiB test file).
- **What changed:**
  - `src/self-prospero.c`: Added `case 0x1440:` alongside `case 0x1423:` (same `KERNEL_ADDRESS_PAGER_TABLE` offset).
  - **Patched SDK requirement:** Compiling for 14.40 requires `ps5-payload-sdk` with `case 0x14400000:` in `crt/kernel.c` (see `patches/sdk-14.40.patch`, also merged upstream in `ps5-payload-dev/sdk`).

## Launching on PS5 (14.40)
1. Run your jailbreak (e.g., [ElNino][elnino]) so an ELF loader (`elfldr`) is listening on port `9021` or **Payload Manager** is available.
2. Send `ftpsrv-ps5-1440.elf` to `<PS5_IP>:9021` (or launch it from Payload Manager).
3. Connect any FTP client to `<PS5_IP>:2121` (anonymous login, passive mode, binary transfers).

## Features
Client software that has been tested include gFTP, Filezilla, WinSCP, curl, and Thunar.
The payload supports a couple of custom SITE commands specifically for the
PS4 and PS5 (executed without prepending SITE). In particular:
 - KILL - kill the FTP server.
 - MTRW - remount /system and /system_ex with write permissions.
 - SELF - toggle on-the-fly SELF to ELF decryption (enabled by default).

Note: the SELF command operates on individual connections so use e.g.,
```console
john@localhost:ftpsrv$ curl -o libkernel.sprx -Q SELF ftp://ps5:2121/system/common/lib/libkernel.sprx
```

## Building for the PS4
Assuming you have the [ps4-payload-sdk][sdk-ps4] installed on a POSIX machine,
the FTP server can be compiled using the following commands:
```console
john@localhost:ftpsrv$ export PS4_PAYLOAD_SDK=/opt/ps4-payload-sdk
john@localhost:ftpsrv$ $PS4_PAYLOAD_SDK/bin/orbis-cmake -B build
john@localhost:ftpsrv$ cmake --build build
```

## Building for the PS5 (including 14.40)
Assuming you have the [ps5-payload-sdk][sdk-ps5] (with `patches/sdk-14.40.patch` / upstream `main` commit `d981b98`) installed on a POSIX machine,
the FTP server can be compiled using the following commands:
```console
john@localhost:ftpsrv$ export PS5_PAYLOAD_SDK=/opt/ps5-payload-sdk
john@localhost:ftpsrv$ $PS5_PAYLOAD_SDK/bin/prospero-cmake -B build
john@localhost:ftpsrv$ cmake --build build
```

## Building for GNU/Linux systems
Assuming you have a compiler toolchain installed on your GNU/Linux system,
the FTP server can be compiled using the following commands:
```console
john@localhost:ftpsrv$ cmake -B build
john@localhost:ftpsrv$ cmake --build build
```

## Known issues
- Some PS5 firmwares below version 4 contain a kernel bug where reading from some SELF
  files causes the read syscall to stall.
- PS5 SELF files on the root (e.g., /SceSysAvControl.elf) cannot be decrypted.
  To work around this, copy the encrypted file to /data/ first and download it
  from there instead and it should be decrypted.

## Credits
- **[ps5-payload-dev](https://github.com/ps5-payload-dev)** — original `ftpsrv` and `ps5-payload-sdk`.
- **[BreadJS / ElNino](https://github.com/BreadJS/elnino)** — 14.40 WebKit chain, `elfldr`/`pldmgr` 14.40 patches, and kernel offset confirmation.

## Reporting Bugs
If you encounter problems with upstream `ftpsrv`, please [file a github issue][issues].

## License
ftpsrv is licensed under the GPLv3+.

[sdk-ps4]: https://github.com/ps4-payload-dev/sdk
[sdk-ps5]: https://github.com/ps5-payload-dev/sdk
[elnino]: https://github.com/BreadJS/elnino
[issues]: https://github.com/ps5-payload-dev/ftpsrv/issues/new
